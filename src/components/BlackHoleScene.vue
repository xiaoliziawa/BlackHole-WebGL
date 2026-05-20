<script setup>
import { onBeforeUnmount, onMounted, ref } from 'vue'
import { Aperture, Gauge, Rotate3D, Sparkles } from 'lucide-vue-next'
import * as THREE from 'three'
import bufferASourceRaw from '../shaders/bufferA.glsl?raw'
import bufferBSourceRaw from '../shaders/bufferB.glsl?raw'
import bufferCSourceRaw from '../shaders/bufferC.glsl?raw'
import bufferDSourceRaw from '../shaders/bufferD.glsl?raw'
import imageSourceRaw from '../shaders/image.glsl?raw'

const canvasHost = ref(null)
const quality = ref(1)
const exposure = ref(0.78)
const zoomDistance = ref(10)

let renderer
let camera
let quadScene
let quad
let animationId = 0
let resizeObserver
let startedAt = performance.now()
let frame = 0
let mouseRelaxFrames = 0
let isDragging = false
let dragStartX = 0
let dragStartY = 0
let dragStartYaw = 0
let dragStartPitch = 0
let orbitYaw = 0.35
let orbitPitch = 0.52
let cameraDistance = 10

const targetA = []
let targetB
let targetC
let targetD
let writeA = 0
let noiseTexture
let diskTexture
let blackTexture
let renderMaterials = []
let displayMaterial

const iResolution = new THREE.Vector3(1, 1, 1)
const iMouse = new THREE.Vector4(0, 0, 0, 0)
const tempSize = new THREE.Vector2()

const vertexShader = `in vec3 position;

void main() {
  gl_Position = vec4(position.xy, 0.0, 1.0);
}
`

const kaliStarsShader = `
#define KALI_ITERATIONS 15
#define KALI_FORMU_PARAM 0.53
#define KALI_VOL_STEPS 13
#define KALI_STEP_SIZE 0.1
#define KALI_ZOOM 0.8
#define KALI_TILE 0.85
#define KALI_BRIGHTNESS 0.005
#define KALI_DARK_MATTER 0.3
#define KALI_DIST_FADING 0.8
#define KALI_SATURATION 0.85

vec3 kaliStars(vec3 from, vec3 dir)
{
  float s = 0.1;
  float fade = 1.0;
  vec3 v = vec3(0.0);

  for (int r = 0; r < KALI_VOL_STEPS; r++) {
    vec3 p = from + s * dir * 0.5;
    p = abs(vec3(KALI_TILE) - mod(p, vec3(KALI_TILE * 2.0)));

    float pa = 0.0;
    float a = 0.0;
    for (int i = 0; i < KALI_ITERATIONS; i++) {
      p = abs(p) / dot(p, p) - KALI_FORMU_PARAM;
      a += abs(length(p) - pa);
      pa = length(p);
    }

    float dm = max(0.0, KALI_DARK_MATTER - a * a * 0.001);
    a *= a * a;
    if (r > 6) fade *= 1.0 - dm;

    v += fade;
    v += vec3(s, s * s, s * s * s * s) * a * KALI_BRIGHTNESS * fade;
    fade *= KALI_DIST_FADING;
    s += KALI_STEP_SIZE;
  }

  return mix(vec3(length(v)), v, KALI_SATURATION) * 0.01;
}
`

function preprocessShader(source, { iterations = null, starfield = false } = {}) {
  let shader = source.replace(/\r/g, '')
  if (iterations) {
    shader = shader.replace(
      /#define\s+ITERATIONS\s+\d+/,
      `#define ITERATIONS ${iterations}`
    )
  }

  shader = shader
    .replace(
      'vec3 angle = vec3(mousePosY * 0.05 + 0.05, 1.0 + mousePosX * 1.0, -0.45);',
      'vec3 angle = vec3(mix(-1.05, 1.05, mousePosY), mix(-3.14159265, 3.14159265, mousePosX), -0.45);'
    )
    .replace(
      'eyepos.x += mousepos.x * 3.0 - 1.5;',
      'eyepos.x += 0.0;'
    )
    .replace(
      'vec3 eyepos = vec3(0.0, -0.0, -10.0);',
      'vec3 eyepos = vec3(0.0, -0.0, -uCameraDistance);'
    )
    .replace(
      'const float far = 15.0;',
      'float far = uCameraDistance + 15.0;'
    )

  if (starfield) {
    shader = shader
      .replace(
        'void mainImage( out vec4 fragColor, in vec2 fragCoord )',
        `${kaliStarsShader}\nvoid mainImage( out vec4 fragColor, in vec2 fragCoord )`
      )
      .replace(
        'vec3 color = vec3(0.0, 0.0, 0.0);',
        'vec3 color = vec3(0.0, 0.0, 0.0);\n    float closestSingularity = 999.0;'
      )
      .replace(
        'RotateCamera(eyevec, eyepos);\n\n    vec3 color = vec3(0.0, 0.0, 0.0);',
        'RotateCamera(eyevec, eyepos);\n    vec3 starRay = eyevec;\n\n    vec3 color = vec3(0.0, 0.0, 0.0);'
      )
      .replace(
        'WarpSpace(eyevec, raypos);\n        raypos += eyevec * far / float(ITERATIONS);',
        'WarpSpace(eyevec, raypos);\n        raypos += eyevec * far / float(ITERATIONS);\n        closestSingularity = min(closestSingularity, length(raypos));'
      )
      .replace(
        'color *= 0.0001;',
        `color *= 0.0001;

    vec3 starsFrom = vec3(1.0 + iTime * 0.002, 0.5 + iTime * 0.001, 0.5);
    vec2 screenCenter = (fragCoord.xy / iResolution.xy - 0.5) * vec2(iResolution.x / iResolution.y, 1.0);
    float screenRadius = length(screenCenter);
    float lensBand = smoothstep(1.25, 0.22, closestSingularity) * smoothstep(0.12, 0.55, closestSingularity) * smoothstep(0.62, 0.12, screenRadius);
    vec3 starDir = normalize(mix(starRay, eyevec, lensBand * 0.82));
    vec3 stars = kaliStars(starsFrom, starDir * KALI_ZOOM);
    vec2 screenUv = fragCoord.xy / iResolution.xy;
    float backgroundVignette = smoothstep(1.18, 0.18, length((screenUv - 0.5) * vec2(iResolution.x / iResolution.y, 1.0)));
    float horizonOcclusion = smoothstep(0.78, 2.10, closestSingularity);
    float diskGuard = smoothstep(0.012, 0.08, length(color));
    color += stars * horizonOcclusion * (1.0 - diskGuard * 0.68) * backgroundVignette * 0.0065;`
      )
  }

  return `precision highp float;
precision highp sampler2D;

uniform vec3 iResolution;
uniform float iTime;
uniform vec4 iMouse;
uniform sampler2D iChannel0;
uniform sampler2D iChannel1;
uniform sampler2D iChannel2;
uniform sampler2D iChannel3;
uniform float uExposure;
uniform float uCameraDistance;

out vec4 outColor;

${shader}

void main() {
  mainImage(outColor, gl_FragCoord.xy);
}
`
}

function preprocessImageShader(source) {
  return preprocessShader(
    source
      .replace(
        'vec3 color = ColorFetch(uv);',
        `vec3 color = ColorFetch(uv);
    vec2 texel = 1.0 / iResolution.xy;
    vec3 blur4 = (
      ColorFetch(uv + vec2(texel.x, 0.0)) +
      ColorFetch(uv - vec2(texel.x, 0.0)) +
      ColorFetch(uv + vec2(0.0, texel.y)) +
      ColorFetch(uv - vec2(0.0, texel.y))
    ) * 0.25;
    color = max(vec3(0.0), color + (color - blur4) * 0.42);`
      )
      .replace('color += GetBloom(uv) * 0.08;', 'color += GetBloom(uv) * 0.045;')
      .replace('color *= 200.0;', 'color *= 132.0 * uExposure;')
  )
}

function createNoiseTexture() {
  const size = 256
  const data = new Uint8Array(size * size * 4)

  for (let i = 0; i < data.length; i += 4) {
    data[i] = Math.random() * 255
    data[i + 1] = Math.random() * 255
    data[i + 2] = Math.random() * 255
    data[i + 3] = 255
  }

  const texture = new THREE.DataTexture(data, size, size, THREE.RGBAFormat)
  texture.wrapS = THREE.RepeatWrapping
  texture.wrapT = THREE.RepeatWrapping
  texture.minFilter = THREE.NearestFilter
  texture.magFilter = THREE.NearestFilter
  texture.needsUpdate = true
  return texture
}

function createDiskTexture() {
  const size = 512
  const data = new Uint8Array(size * size * 4)

  for (let y = 0; y < size; y++) {
    for (let x = 0; x < size; x++) {
      const u = x / size
      const v = y / size
      const flow = Math.sin(u * 72 + Math.sin(v * 18) * 3.4) * 0.5 + 0.5
      const grain = Math.random() * 0.34
      const filament = Math.pow(Math.max(0, flow * 0.72 + grain), 1.7)
      const ember = Math.sin((u + v) * 42) * 0.18 + 0.82
      const index = (y * size + x) * 4

      data[index] = Math.min(255, (170 + filament * 85) * ember)
      data[index + 1] = Math.min(255, 92 + filament * 128)
      data[index + 2] = Math.min(255, 34 + filament * 78)
      data[index + 3] = 255
    }
  }

  const texture = new THREE.DataTexture(data, size, size, THREE.RGBAFormat)
  texture.wrapS = THREE.RepeatWrapping
  texture.wrapT = THREE.RepeatWrapping
  texture.minFilter = THREE.LinearFilter
  texture.magFilter = THREE.LinearFilter
  texture.needsUpdate = true
  return texture
}

function createBlackTexture() {
  const texture = new THREE.DataTexture(new Uint8Array([0, 0, 0, 255]), 1, 1, THREE.RGBAFormat)
  texture.minFilter = THREE.NearestFilter
  texture.magFilter = THREE.NearestFilter
  texture.needsUpdate = true
  return texture
}

function createTarget(width = 1, height = 1) {
  return new THREE.WebGLRenderTarget(width, height, {
    type: THREE.HalfFloatType,
    minFilter: THREE.LinearFilter,
    magFilter: THREE.LinearFilter,
    wrapS: THREE.ClampToEdgeWrapping,
    wrapT: THREE.ClampToEdgeWrapping,
    depthBuffer: false,
    stencilBuffer: false,
  })
}

function createMaterial(source, options) {
  return new THREE.RawShaderMaterial({
    glslVersion: THREE.GLSL3,
    vertexShader,
    fragmentShader: preprocessShader(source, options),
    uniforms: {
      iResolution: { value: iResolution },
      iTime: { value: 0 },
      iMouse: { value: iMouse },
      iChannel0: { value: noiseTexture },
      iChannel1: { value: diskTexture },
      iChannel2: { value: blackTexture },
      iChannel3: { value: targetD?.texture ?? blackTexture },
      uExposure: { value: exposure.value },
      uCameraDistance: { value: cameraDistance },
    },
  })
}

function createDisplayMaterial(source) {
  return new THREE.RawShaderMaterial({
    glslVersion: THREE.GLSL3,
    vertexShader,
    fragmentShader: preprocessImageShader(source),
    uniforms: {
      iResolution: { value: iResolution },
      iTime: { value: 0 },
      iMouse: { value: iMouse },
      iChannel0: { value: targetA[0].texture },
      iChannel1: { value: noiseTexture },
      iChannel2: { value: targetC.texture },
      iChannel3: { value: targetD.texture },
      uExposure: { value: exposure.value },
      uCameraDistance: { value: cameraDistance },
    },
  })
}

function initScene() {
  sceneSetup()
  textureSetup()
  targetSetup()
  materialSetup()
}

function sceneSetup() {
  quadScene = new THREE.Scene()
  camera = new THREE.OrthographicCamera(-1, 1, 1, -1, 0, 1)
  renderer = new THREE.WebGLRenderer({
    antialias: false,
    alpha: false,
    powerPreference: 'high-performance',
  })
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 1.5))
  renderer.setClearColor(0x000000, 1)
  renderer.domElement.setAttribute('aria-label', 'Shadertoy 风格黑洞引力透镜动画')
  renderer.domElement.className = 'black-hole-canvas'
  canvasHost.value.appendChild(renderer.domElement)

  quad = new THREE.Mesh(new THREE.PlaneGeometry(2, 2), new THREE.MeshBasicMaterial())
  quad.frustumCulled = false
  quadScene.add(quad)
}

function textureSetup() {
  noiseTexture = createNoiseTexture()
  diskTexture = createDiskTexture()
  blackTexture = createBlackTexture()
}

function targetSetup() {
  targetA[0] = createTarget()
  targetA[1] = createTarget()
  targetB = createTarget()
  targetC = createTarget()
  targetD = createTarget()
}

function materialSetup() {
  renderMaterials = [
    createMaterial(bufferASourceRaw, { iterations: 220, starfield: true }),
    createMaterial(bufferBSourceRaw),
    createMaterial(bufferCSourceRaw),
    createMaterial(bufferDSourceRaw),
  ]
  displayMaterial = createDisplayMaterial(imageSourceRaw)
}

function setCommonUniforms(material, time) {
  material.uniforms.iTime.value = time
  material.uniforms.iResolution.value = iResolution
  material.uniforms.iMouse.value = iMouse
  material.uniforms.uExposure.value = exposure.value
  material.uniforms.uCameraDistance.value = cameraDistance
}

function renderPass(material, target, channels, time) {
  setCommonUniforms(material, time)
  for (const [name, texture] of Object.entries(channels)) {
    material.uniforms[name].value = texture
  }
  quad.material = material
  renderer.setRenderTarget(target)
  renderer.render(quadScene, camera)
}

function renderFrame(now) {
  animationId = requestAnimationFrame(renderFrame)

  const time = (now - startedAt) * 0.001
  const currentWrite = writeA
  const previousRead = 1 - writeA

  mouseRelaxFrames = Math.max(0, mouseRelaxFrames - 1)
  iMouse.z = mouseRelaxFrames > 0 || frame < 8 ? 2 : 0

  renderPass(
    renderMaterials[0],
    targetA[currentWrite],
    {
      iChannel0: noiseTexture,
      iChannel1: diskTexture,
      iChannel2: frame === 0 ? blackTexture : targetA[previousRead].texture,
      iChannel3: blackTexture,
    },
    time
  )

  renderPass(renderMaterials[1], targetB, { iChannel0: targetA[currentWrite].texture }, time)
  renderPass(renderMaterials[2], targetC, { iChannel0: targetB.texture }, time)
  renderPass(renderMaterials[3], targetD, { iChannel0: targetC.texture }, time)

  renderPass(
    displayMaterial,
    null,
    {
      iChannel0: targetA[currentWrite].texture,
      iChannel1: noiseTexture,
      iChannel2: targetC.texture,
      iChannel3: targetD.texture,
    },
    time
  )

  writeA = previousRead
  frame += 1
}

function resize() {
  if (!canvasHost.value || !renderer) return

  const { width, height } = canvasHost.value.getBoundingClientRect()
  const safeWidth = Math.max(1, Math.floor(width))
  const safeHeight = Math.max(1, Math.floor(height))
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 1.5) * quality.value)
  renderer.setSize(safeWidth, safeHeight, false)
  renderer.getDrawingBufferSize(tempSize)
  iResolution.set(tempSize.x, tempSize.y, 1)
  syncOrbitMouse()

  for (const target of [targetA[0], targetA[1], targetB, targetC, targetD]) {
    target?.setSize(tempSize.x, tempSize.y)
  }

  frame = 0
}

function syncOrbitMouse() {
  iMouse.x = orbitYaw * iResolution.x
  iMouse.y = orbitPitch * iResolution.y
}

function setDragFromPointer(event) {
  const rect = canvasHost.value.getBoundingClientRect()
  const dx = (event.clientX - dragStartX) / Math.max(1, rect.width)
  const dy = (event.clientY - dragStartY) / Math.max(1, rect.height)
  orbitYaw = (dragStartYaw + dx * 0.9) % 1
  if (orbitYaw < 0) orbitYaw += 1
  orbitPitch = THREE.MathUtils.clamp(dragStartPitch - dy * 1.2, 0.08, 0.92)
  syncOrbitMouse()
}

function startDrag(event) {
  isDragging = true
  dragStartX = event.clientX
  dragStartY = event.clientY
  dragStartYaw = orbitYaw
  dragStartPitch = orbitPitch
  canvasHost.value.setPointerCapture?.(event.pointerId)
  setDragFromPointer(event)
  mouseRelaxFrames = 10
}

function updatePointer(event) {
  if (!isDragging) return
  setDragFromPointer(event)
  mouseRelaxFrames = 10
}

function endDrag(event) {
  if (!isDragging) return
  isDragging = false
  canvasHost.value.releasePointerCapture?.(event.pointerId)
  mouseRelaxFrames = 10
}

function handleWheel(event) {
  event.preventDefault()
  const scale = Math.exp(event.deltaY * 0.0012)
  cameraDistance = THREE.MathUtils.clamp(cameraDistance * scale, 4.2, 18)
  zoomDistance.value = cameraDistance
  mouseRelaxFrames = 14
  frame = 0
}

function handleZoomInput() {
  cameraDistance = zoomDistance.value
  mouseRelaxFrames = 14
  frame = 0
}

function handleQualityInput() {
  resize()
}

onMounted(() => {
  initScene()
  resizeObserver = new ResizeObserver(resize)
  resizeObserver.observe(canvasHost.value)
  canvasHost.value.addEventListener('pointerdown', startDrag)
  canvasHost.value.addEventListener('pointermove', updatePointer)
  canvasHost.value.addEventListener('pointerup', endDrag)
  canvasHost.value.addEventListener('pointercancel', endDrag)
  canvasHost.value.addEventListener('wheel', handleWheel, { passive: false })
  resize()
  animationId = requestAnimationFrame(renderFrame)
})

onBeforeUnmount(() => {
  cancelAnimationFrame(animationId)
  canvasHost.value?.removeEventListener('pointerdown', startDrag)
  canvasHost.value?.removeEventListener('pointermove', updatePointer)
  canvasHost.value?.removeEventListener('pointerup', endDrag)
  canvasHost.value?.removeEventListener('pointercancel', endDrag)
  canvasHost.value?.removeEventListener('wheel', handleWheel)
  resizeObserver?.disconnect()
  quad?.geometry.dispose()
  quad?.material.dispose()
  for (const material of renderMaterials) {
    material.dispose()
  }
  displayMaterial?.dispose()
  for (const target of [targetA[0], targetA[1], targetB, targetC, targetD]) {
    target?.dispose()
  }
  noiseTexture?.dispose()
  diskTexture?.dispose()
  blackTexture?.dispose()
  renderer?.dispose()
  renderer?.domElement?.remove()
})
</script>

<template>
  <main class="black-hole-page">
    <section class="stage" ref="canvasHost">
      <div class="hud hud-top">
        <div class="brand-mark">
          <Aperture :size="20" stroke-width="1.7" />
          <span>BlackHole</span>
        </div>
      </div>

      <aside class="control-panel" aria-label="黑洞渲染参数控制">
        <div class="panel-title">
          <Sparkles :size="18" stroke-width="1.8" />
          <span>Render Controls</span>
        </div>

        <label class="control">
          <span><Gauge :size="16" /> 渲染质量</span>
          <input
            v-model.number="quality"
            type="range"
            min="0.45"
            max="1"
            step="0.01"
            @input="handleQualityInput"
          />
        </label>

        <label class="control">
          <span><Rotate3D :size="16" /> 亮度曝光</span>
          <input v-model.number="exposure" type="range" min="0.55" max="1.8" step="0.01" />
        </label>

        <label class="control">
          <span><Rotate3D :size="16" /> 镜头距离</span>
          <input
            v-model.number="zoomDistance"
            type="range"
            min="4.2"
            max="18"
            step="0.1"
            @input="handleZoomInput"
          />
        </label>
      </aside>
    </section>
  </main>
</template>
