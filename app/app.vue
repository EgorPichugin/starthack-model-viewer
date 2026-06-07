<script setup lang="ts">
import { Box3, Color, DirectionalLight, GridHelper, Group, HemisphereLight, Material, Mesh, MeshStandardMaterial, PerspectiveCamera, PlaneGeometry, Scene, ShadowMaterial, Vector3, WebGLRenderer } from 'three'
import { OBJLoader } from 'three/examples/jsm/loaders/OBJLoader.js'
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js'

const modelUrl = 'https://starthack-backend-production.up.railway.app/obj-files/model.obj'
const statusUrl = 'https://starthack-backend-production.up.railway.app/status'
const backendOrigin = 'https://starthack-backend-production.up.railway.app'
const statusPollIntervalMs = 1500

type BackendStatus = {
  status: 'busy' | 'ready' | string
  is_processing: boolean
  latest_obj?: {
    filename?: string
    download_url?: string
    size_bytes?: number
  } | null
}

const viewerEl = ref<HTMLElement | null>(null)
const isLoading = ref(false)
const hasModel = ref(false)
const status = ref('Ready')

let renderer: WebGLRenderer | null = null
let camera: PerspectiveCamera | null = null
let scene: Scene | null = null
let controls: OrbitControls | null = null
let currentModel: Group | null = null
let currentModelSize = { height: 3, width: 3, depth: 3 }
let frameId = 0
let isUnmounted = false
let resizeObserver: ResizeObserver | null = null

const centerModel = (model: Group) => {
  const bounds = new Box3().setFromObject(model)
  const size = bounds.getSize(new Vector3())
  const center = bounds.getCenter(new Vector3())
  const largestSide = Math.max(size.x, size.y, size.z) || 1
  const scale = 3 / largestSide
  const wrapper = new Group()

  model.scale.setScalar(scale)
  model.position.set(-center.x * scale, -center.y * scale, -center.z * scale)
  wrapper.add(model)
  wrapper.position.y = (size.y * scale) / 2

  return {
    model: wrapper,
    height: size.y * scale || 3,
    width: size.x * scale || 3,
    depth: size.z * scale || 3,
  }
}

const applyRotation = () => {
  if (!currentModel) return

  currentModel.position.y = currentModelSize.height / 2
}

const rotateModel = (axis: 'x' | 'y' | 'z', direction: -1 | 1) => {
  if (!currentModel) {
    status.value = 'Load a model first'
    return
  }

  currentModel.rotation[axis] += direction * (Math.PI / 2)
  applyRotation()
  status.value = `Rotated ${axis.toUpperCase()} ${direction > 0 ? '+90' : '-90'}`
}

const tuneMaterial = (material: Material) => {
  if (material instanceof MeshStandardMaterial) {
    material.roughness = material.map ? 0.82 : 0.68
    material.metalness = material.metalness ?? 0.08
    material.needsUpdate = true
    return
  }

  if ('needsUpdate' in material) {
    material.needsUpdate = true
  }
}

const prepareModel = (model: Group) => {
  model.traverse((child) => {
    if (!(child instanceof Mesh)) return

    child.castShadow = true
    child.receiveShadow = true

    if (!child.material) {
      child.material = new MeshStandardMaterial({
        color: new Color('#d9cbb8'),
        roughness: 0.68,
        metalness: 0.08,
      })
    }

    const materials = Array.isArray(child.material) ? child.material : [child.material]
    materials.forEach(tuneMaterial)
  })
}

const loadObjWithMaterials = async (objText: string) => {
  return new OBJLoader().parse(objText)
}

const getModelUrl = (downloadUrl?: string) => {
  return downloadUrl ? new URL(downloadUrl, backendOrigin).toString() : null
}

const parseBackendStatus = (payload: unknown): BackendStatus => {
  if (!payload || typeof payload !== 'object') {
    throw new Error('Unexpected status response')
  }

  const data = payload as Partial<BackendStatus>

  if (typeof data.status !== 'string' || typeof data.is_processing !== 'boolean') {
    throw new Error('Unexpected status response')
  }

  if (data.latest_obj !== undefined && data.latest_obj !== null) {
    const latestObj = data.latest_obj as BackendStatus['latest_obj']

    if (
      typeof latestObj !== 'object'
      || (latestObj.download_url !== undefined && typeof latestObj.download_url !== 'string')
    ) {
      throw new Error('Unexpected status response')
    }
  }

  return data as BackendStatus
}

const sleep = (ms: number) => {
  return new Promise((resolve) => window.setTimeout(resolve, ms))
}

const waitForBackendReady = async () => {
  while (!isUnmounted) {
    const response = await fetch(statusUrl, {
      method: 'GET',
      headers: {
        accept: 'application/json',
      },
      cache: 'no-store',
    })

    if (!response.ok) {
      throw new Error(`Status request failed with ${response.status}`)
    }

    const backendStatus = parseBackendStatus(await response.json())

    if (backendStatus.status === 'ready' && !backendStatus.is_processing) {
      return getModelUrl(backendStatus.latest_obj?.download_url)
    }

    if (backendStatus.status !== 'busy' && backendStatus.is_processing === false) {
      throw new Error(`Unexpected backend status: ${backendStatus.status}`)
    }

    status.value = 'Preparing model'
    await sleep(statusPollIntervalMs)
  }

  return null
}

const focusCameraOnModel = (modelSize: { height: number, width: number, depth: number }) => {
  if (!camera || !controls) return

  const target = new Vector3(0, modelSize.height / 2, 0)
  const largestSide = Math.max(modelSize.height, modelSize.width, modelSize.depth, 1)
  const distance = Math.max(4.2, largestSide * 1.65)

  controls.target.copy(target)
  camera.position.set(distance * 0.72, target.y + distance * 0.36, distance)
  camera.near = 0.01
  camera.far = Math.max(100, distance * 12)
  camera.lookAt(target)
  camera.updateProjectionMatrix()
  controls.update()
}

const resizeViewer = () => {
  if (!viewerEl.value || !renderer || !camera) return

  const { clientWidth, clientHeight } = viewerEl.value
  renderer.setSize(clientWidth, clientHeight, false)
  camera.aspect = clientWidth / Math.max(clientHeight, 1)
  camera.updateProjectionMatrix()
}

const animate = () => {
  frameId = requestAnimationFrame(animate)
  controls?.update()

  if (renderer && scene && camera) {
    renderer.render(scene, camera)
  }
}

const setupScene = () => {
  if (!viewerEl.value) return

  scene = new Scene()
  scene.background = new Color('#071423')

  camera = new PerspectiveCamera(38, 1, 0.1, 100)
  camera.position.set(3.2, 2.4, 4.2)

  renderer = new WebGLRenderer({ antialias: true })
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))
  renderer.shadowMap.enabled = true
  viewerEl.value.appendChild(renderer.domElement)

  const hemiLight = new HemisphereLight('#dbeafe', '#172554', 2.2)
  scene.add(hemiLight)

  const keyLight = new DirectionalLight('#e0f2fe', 3.5)
  keyLight.position.set(4, 6, 3)
  keyLight.castShadow = true
  keyLight.shadow.mapSize.set(2048, 2048)
  scene.add(keyLight)

  const floor = new Mesh(
    new PlaneGeometry(10, 10),
    new ShadowMaterial({ color: '#020617', opacity: 0.28 }),
  )
  floor.rotation.x = -Math.PI / 2
  floor.receiveShadow = true
  scene.add(floor)

  const grid = new GridHelper(10, 20, '#38bdf8', '#1e3a8a')
  grid.position.y = 0.002
  scene.add(grid)

  controls = new OrbitControls(camera, renderer.domElement)
  controls.enableDamping = true
  controls.target.set(0, 1.35, 0)
  controls.maxDistance = 12
  controls.minDistance = 1.5

  resizeObserver = new ResizeObserver(resizeViewer)
  resizeObserver.observe(viewerEl.value)
  resizeViewer()
  animate()
  void updateModel()
}

const updateModel = async () => {
  if (!scene || isLoading.value) return

  isLoading.value = true
  status.value = 'Preparing model'

  try {
    const readyModelUrl = await waitForBackendReady()

    if (isUnmounted) return

    if (!readyModelUrl) {
      if (currentModel) {
        scene.remove(currentModel)
      }

      currentModel = null
      hasModel.value = false
      status.value = 'No obj to display'
      return
    }

    status.value = 'Loading model'

    const response = await fetch(readyModelUrl, {
      method: 'GET',
      headers: {
        accept: 'application/json',
      },
      cache: 'no-store',
    })

    if (!response.ok) {
      throw new Error(`Request failed with ${response.status}`)
    }

    const objText = await response.text()
    const nextModel = await loadObjWithMaterials(objText)

    prepareModel(nextModel)
    const centered = centerModel(nextModel)

    if (currentModel) {
      scene.remove(currentModel)
    }

    currentModel = centered.model
    hasModel.value = true
    currentModelSize = {
      height: centered.height,
      width: centered.width,
      depth: centered.depth,
    }
    scene.add(currentModel)
    applyRotation()
    focusCameraOnModel(currentModelSize)
    status.value = 'Model updated'
  } catch (error) {
    status.value = error instanceof Error ? error.message : 'Could not load model'
  } finally {
    isLoading.value = false
  }
}

onMounted(setupScene)

onBeforeUnmount(() => {
  isUnmounted = true
  cancelAnimationFrame(frameId)
  resizeObserver?.disconnect()
  controls?.dispose()
  renderer?.dispose()
  renderer?.domElement.remove()
})
</script>

<template>
  <main class="viewer-app">
    <NuxtRouteAnnouncer />

    <section
      ref="viewerEl"
      class="viewer"
      aria-label="Fashion 3D model viewer"
    />

    <div class="topbar">
      <div>
        <p class="eyebrow">300Bugs Viewer</p>
        <p class="status">
          <span
            v-if="isLoading"
            class="loading-spinner"
            aria-hidden="true"
          />
          {{ status }}
        </p>
      </div>

      <div class="actions">
        <button
          class="viewer-button"
          type="button"
          :disabled="isLoading"
          @click="updateModel"
        >
          <span
            v-if="isLoading"
            class="button-spinner"
            aria-hidden="true"
          />
          <span>{{ isLoading ? 'Updating' : 'Update' }}</span>
        </button>

        <div class="rotation-controls" aria-label="Rotate model">
          <button
            class="axis-button"
            type="button"
            :disabled="isLoading || !hasModel"
            @click="rotateModel('x', 1)"
          >
            X+90
          </button>
          <button
            class="axis-button"
            type="button"
            :disabled="isLoading || !hasModel"
            @click="rotateModel('y', 1)"
          >
            Y+90
          </button>
          <button
            class="axis-button"
            type="button"
            :disabled="isLoading || !hasModel"
            @click="rotateModel('z', 1)"
          >
            Z+90
          </button>
          <button
            class="axis-button"
            type="button"
            :disabled="isLoading || !hasModel"
            @click="rotateModel('x', -1)"
          >
            X-90
          </button>
          <button
            class="axis-button"
            type="button"
            :disabled="isLoading || !hasModel"
            @click="rotateModel('y', -1)"
          >
            Y-90
          </button>
          <button
            class="axis-button"
            type="button"
            :disabled="isLoading || !hasModel"
            @click="rotateModel('z', -1)"
          >
            Z-90
          </button>
        </div>
      </div>
    </div>
  </main>
</template>

<style>
* {
  box-sizing: border-box;
}

html,
body,
#__nuxt {
  width: 100%;
  height: 100%;
  margin: 0;
}

body {
  color: #e0f2fe;
  font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  overflow: hidden;
}

button {
  font: inherit;
}
</style>

<style scoped>
.viewer-app {
  position: relative;
  width: 100vw;
  height: 100vh;
  min-height: 520px;
  overflow: hidden;
  background:
    radial-gradient(circle at 50% 12%, rgba(56, 189, 248, 0.18), transparent 34%),
    linear-gradient(180deg, #0b1b32 0%, #071423 54%, #020617 100%);
}

.viewer {
  width: 100%;
  height: 100%;
}

.viewer :deep(canvas) {
  display: block;
  width: 100%;
  height: 100%;
}

.topbar {
  position: absolute;
  top: 24px;
  left: 24px;
  right: 24px;
  z-index: 2;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  pointer-events: none;
}

.eyebrow,
.status {
  margin: 0;
  text-shadow: 0 1px 18px rgba(2, 6, 23, 0.9);
}

.eyebrow {
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 0;
  text-transform: uppercase;
}

.status {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-top: 4px;
  color: #bae6fd;
  font-size: 14px;
}

.loading-spinner,
.button-spinner {
  display: inline-block;
  flex: 0 0 auto;
  border-radius: 999px;
  border-style: solid;
  animation: spin 800ms linear infinite;
}

.loading-spinner {
  width: 14px;
  height: 14px;
  border-width: 2px;
  border-color: rgba(186, 230, 253, 0.28);
  border-top-color: #bae6fd;
}

.button-spinner {
  width: 16px;
  height: 16px;
  border-width: 2px;
  border-color: rgba(248, 250, 252, 0.28);
  border-top-color: #f8fafc;
}

.actions {
  display: flex;
  flex-wrap: wrap;
  justify-content: flex-end;
  gap: 10px;
  pointer-events: auto;
}

.viewer-button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  min-width: 104px;
  min-height: 44px;
  border: 1px solid rgba(125, 211, 252, 0.38);
  border-radius: 8px;
  background: #0ea5e9;
  color: #f8fafc;
  cursor: pointer;
  font-weight: 700;
  pointer-events: auto;
  transition:
    background 160ms ease,
    border-color 160ms ease,
    color 160ms ease,
    transform 160ms ease;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}

.viewer-button.secondary {
  background: rgba(15, 23, 42, 0.84);
  color: #e0f2fe;
}

.viewer-button:hover:not(:disabled) {
  background: #22c55e;
  border-color: #22c55e;
  color: #052e16;
  transform: translateY(-1px);
}

.viewer-button:disabled {
  cursor: wait;
  opacity: 0.72;
}

.rotation-controls {
  display: grid;
  grid-template-columns: repeat(3, 58px);
  gap: 8px;
}

.axis-button {
  width: 58px;
  height: 44px;
  border: 1px solid rgba(125, 211, 252, 0.32);
  border-radius: 8px;
  background: rgba(15, 23, 42, 0.86);
  color: #e0f2fe;
  cursor: pointer;
  font-size: 13px;
  font-weight: 700;
  transition:
    background 160ms ease,
    border-color 160ms ease,
    color 160ms ease,
    transform 160ms ease;
}

.axis-button:hover:not(:disabled) {
  background: #22c55e;
  border-color: #22c55e;
  color: #052e16;
  transform: translateY(-1px);
}

.axis-button:disabled {
  cursor: wait;
  opacity: 0.54;
}

@media (max-width: 640px) {
  .viewer-app {
    min-height: 100svh;
  }

  .topbar {
    top: 16px;
    left: 16px;
    right: 16px;
  }

  .status {
    max-width: 52vw;
    font-size: 13px;
  }

  .actions {
    gap: 8px;
  }

  .rotation-controls {
    grid-template-columns: repeat(3, 52px);
    gap: 6px;
  }

  .axis-button {
    width: 52px;
    height: 40px;
    font-size: 12px;
  }
}
</style>
