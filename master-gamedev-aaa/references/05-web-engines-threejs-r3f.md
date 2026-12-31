# Web Engines: Three.js, React Three Fiber & Web Playtest

Total bundled skills: **31**


## Index

- **`r3f-component-patterns`** (GameStudio-main): Advanced React Three Fiber component patterns including reusable components, hooks, composition, and performance optimization
- **`r3f-ecs-integration`** (GameStudio-main): Integrate Entity Component System architecture with React Three Fiber for high-performance declarative 3D games
- **`r3f-mobile-patterns`** (GameStudio-main): Mobile-specific React Three Fiber patterns including touch controls, device adaptation, battery optimization, and responsive layouts
- **`r3f-performance`** (GameStudio-main): React Three Fiber performance optimization with memoization, instancing, LOD, suspense, and mobile-specific optimizations
- **`r3f-state-management`** (GameStudio-main): State management in React Three Fiber using Zustand, React Context, and global stores for game state
- **`threejs-animation`** (GameStudio-main): Three.js animation - keyframe animation, skeletal animation, morph targets, animation mixing. Use when animating objects, playing GLTF animations, creating procedural motion, or bl...
- **`threejs-animation-systems`** (GameStudio-main): Three.js animation implementation with AnimationMixer, clips, actions, blending, and skeletal animation for characters
- **`threejs-best-practices`** (GameStudio-main): Comprehensive best practices for Three.js development including optimization, architecture, debugging, and production deployment
- **`threejs-camera-controls`** (GameStudio-main): Camera systems for Three.js including orbit controls, first-person, third-person, and cinematic cameras
- **`threejs-environment-maps`** (GameStudio-main): Environment mapping and IBL (Image-Based Lighting) in Three.js including HDRI loading, skyboxes, reflection probes, and dynamic environment maps
- **`threejs-fog`** (GameStudio-main): Fog and atmospheric effects in Three.js including linear fog, exponential fog, distance-based fading, and custom atmospheric shaders
- **`threejs-geometry-management`** (GameStudio-main): Efficient geometry creation, management, and optimization including BufferGeometry, instancing, and custom geometry for mobile performance
- **`threejs-gltf-loading`** (awesome-gamedev-agent-skills-main): Loads glTF/GLB models into three.js r188 and plays their animations: GLTFLoader, DRACO, Meshopt and KTX2 decoders, AnimationMixer cross-fades and SkeletonUtils clones. Use when a m...
- **`threejs-instancing-advanced`** (GameStudio-main): Advanced instancing techniques in Three.js including InstancedMesh, dynamic updates, LOD instancing, frustum culling, and custom attributes
- **`threejs-lighting`** (GameStudio-main): Comprehensive lighting systems for Three.js including ambient, directional, point, spot, and hemisphere lights with optimization strategies
- **`threejs-loaders`** (GameStudio-main): Three.js asset loading - GLTF, textures, images, models, async patterns. Use when loading 3D models, textures, HDR environments, or managing loading progress.
- **`threejs-material-systems`** (GameStudio-main): Comprehensive material management including all Three.js material types, custom shaders, material pooling, and mobile optimization
- **`threejs-materials-lighting`** (awesome-gamedev-agent-skills-main): Lights and shades three.js r188 scenes: standard, physical and unlit materials, lights, shadows, HDR environment lighting and tone mapping. Use when a mesh renders black or washed ...
- **`threejs-math-utilities`** (GameStudio-main): Essential math utilities for Three.js game development including vector operations, quaternions, interpolation, curves, and collision helpers
- **`threejs-model-loading`** (GameStudio-main): Load and optimize 3D models in GLTF, FBX, and OBJ formats with compression, progressive loading, and mobile optimization
- **`threejs-particles`** (GameStudio-main): Particle systems for Three.js including GPU particles, instanced particles, particle emitters, and effects
- **`threejs-pbr-materials`** (GameStudio-main): Physically-Based Rendering materials in Three.js including metalness-roughness workflow, clear coat, transmission, and material optimization
- **`threejs-performance-profiling`** (GameStudio-main): Performance profiling and optimization for Three.js including FPS monitoring, draw call analysis, memory profiling, and bottleneck identification
- **`threejs-postprocessing`** (GameStudio-main): Three.js post-processing - EffectComposer, bloom, DOF, screen effects. Use when adding visual effects, color grading, blur, glow, or creating custom screen-space shaders.
- **`threejs-raycasting`** (GameStudio-main): Mouse and touch interaction using raycasting for object picking, collision detection, and UI interaction in Three.js
- **`threejs-scene-setup`** (awesome-gamedev-agent-skills-main): Sets up and debugs a plain three.js r188 game or 3D scene: import maps, Scene, PerspectiveCamera and WebGLRenderer, setAnimationLoop with Timer, resize, OrbitControls and WebGPURen...
- **`threejs-shaders`** (GameStudio-main): Three.js shaders - GLSL, ShaderMaterial, uniforms, custom effects. Use when creating custom visual effects, modifying vertices, writing fragment shaders, or extending built-in mate...
- **`threejs-shadows`** (GameStudio-main): Shadow configuration and optimization for Three.js including shadow maps, CSM, PCFSS, and mobile shadow strategies
- **`threejs-sprites`** (GameStudio-main): Sprites and billboards in Three.js including sprite materials, texture atlases, sprite animation, and particle sprites
- **`threejs-texture-management`** (GameStudio-main): Texture loading, compression, atlasing, and memory optimization for mobile Three.js applications
- **`web-game-playtest`** (awesome-gamedev-agent-skills-main): Playtests a browser game through real inputs and verifies the result with screenshots, game state and browser errors. Use for a playable web build, a canvas smoke test, an automate...


## Skill: `r3f-component-patterns`
*Source: GameStudio-main*

# React Three Fiber Component Patterns

## When to Use

Use this skill when:
- Building reusable 3D components with R3F
- Structuring React Three.js applications
- Implementing component composition
- Creating custom R3F hooks
- Optimizing React component performance

## Core Principles

1. **Declarative**: Define 3D scenes with JSX
2. **Reusable**: Create component libraries
3. **Composable**: Build complex scenes from simple parts
4. **Type-Safe**: Full TypeScript support
5. **Performance**: Use React.memo and useMemo
6. **Props-Driven**: Configure via props, not imperative code

## Implementation

### 1. Basic Component Patterns

```typescript
// components/Box.tsx
import { useRef } from 'react';
import { useFrame } from '@react-three/fiber';
import { Mesh } from 'three';

interface BoxProps {
  position?: [number, number, number];
  color?: string;
  scale?: number;
  rotationSpeed?: number;
  onClick?: () => void;
}

export function Box({
  position = [0, 0, 0],
  color = 'hotpink',
  scale = 1,
  rotationSpeed = 1,
  onClick,
}: BoxProps) {
  const meshRef = useRef<Mesh>(null);

  useFrame((state, delta) => {
    if (meshRef.current) {
      meshRef.current.rotation.y += delta * rotationSpeed;
    }
  });

  return (
    <mesh ref={meshRef} position={position} scale={scale} onClick={onClick}>
      <boxGeometry args={[1, 1, 1]} />
      <meshStandardMaterial color={color} />
    </mesh>
  );
}
```

### 2. Compound Components

```typescript
// components/Player.tsx
import { useRef } from 'react';
import { Group } from 'three';

interface PlayerProps {
  position?: [number, number, number];
  color?: string;
}

export function Player({ position = [0, 0, 0], color = 'blue' }: PlayerProps) {
  const groupRef = useRef<Group>(null);

  return (
    <group ref={groupRef} position={position}>
      {/* Body */}
      <mesh position={[0, 1, 0]} castShadow>
        <boxGeometry args={[1, 2, 1]} />
        <meshStandardMaterial color={color} />
      </mesh>

      {/* Head */}
      <mesh position={[0, 2.5, 0]} castShadow>
        <sphereGeometry args={[0.5, 16, 16]} />
        <meshStandardMaterial color={color} />
      </mesh>

      {/* Arms */}
      <mesh position={[-0.75, 1, 0]} castShadow>
        <boxGeometry args={[0.3, 1.5, 0.3]} />
        <meshStandardMaterial color={color} />
      </mesh>
      <mesh position={[0.75, 1, 0]} castShadow>
        <boxGeometry args={[0.3, 1.5, 0.3]} />
        <meshStandardMaterial color={color} />
      </mesh>
    </group>
  );
}
```

### 3. Container Components

```typescript
// components/Scene.tsx
import { Environment, OrbitControls } from '@react-three/drei';
import { ReactNode } from 'react';

interface SceneProps {
  children: ReactNode;
  enableControls?: boolean;
  environment?: 'sunset' | 'dawn' | 'night' | 'warehouse' | 'forest' | 'apartment';
  shadows?: boolean;
}

export function Scene({
  children,
  enableControls = true,
  environment = 'sunset',
  shadows = true,
}: SceneProps) {
  return (
    <>
      {/* Lighting */}
      <ambientLight intensity={0.4} />
      <directionalLight
        position={[5, 10, 5]}
        intensity={0.8}
        castShadow={shadows}
        shadow-mapSize={[1024, 1024]}
      />

      {/* Environment */}
      <Environment preset={environment} />

      {/* Controls */}
      {enableControls && (
        <OrbitControls
          enableDamping
          dampingFactor={0.05}
          enableZoom
          enablePan={false}
        />
      )}

      {/* Ground */}
      <mesh rotation={[-Math.PI / 2, 0, 0]} receiveShadow={shadows}>
        <planeGeometry args={[100, 100]} />
        <meshStandardMaterial color="#333" />
      </mesh>

      {/* User content */}
      {children}
    </>
  );
}
```

### 4. Render Props Pattern

```typescript
// components/WithHover.tsx
import { useState } from 'react';
import { ThreeEvent } from '@react-three/fiber';

interface WithHoverProps {
  children: (hovered: boolean, handlers: {
    onPointerOver: (e: ThreeEvent<PointerEvent>) => void;
    onPointerOut: (e: ThreeEvent<PointerEvent>) => void;
  }) => JSX.Element;
}

export function WithHover({ children }: WithHoverProps) {
  const [hovered, setHovered] = useState(false);

  const handlers = {
    onPointerOver: (e: ThreeEvent<PointerEvent>) => {
      e.stopPropagation();
      setHovered(true);
    },
    onPointerOut: (e: ThreeEvent<PointerEvent>) => {
      e.stopPropagation();
      setHovered(false);
    },
  };

  return children(hovered, handlers);
}

// Usage
function InteractiveBox() {
  return (
    <WithHover>
      {(hovered, handlers) => (
        <mesh {...handlers}>
          <boxGeometry />
          <meshStandardMaterial color={hovered ? 'orange' : 'hotpink'} />
        </mesh>
      )}
    </WithHover>
  );
}
```

### 5. Custom Hooks

```typescript
// hooks/useAnimation.ts
import { useRef, useEffect } from 'react';
import { useFrame } from '@react-three/fiber';

interface AnimationConfig {
  duration: number;
  loop?: boolean;
  easing?: (t: number) => number;
}

export function useAnimation(
  callback: (progress: number) => void,
  config: AnimationConfig
) {
  const startTimeRef = useRef<number | null>(null);
  const { duration, loop = false, easing = (t) => t } = config;

  useFrame((state) => {
    if (startTimeRef.current === null) {
      startTimeRef.current = state.clock.elapsedTime;
    }

    const elapsed = state.clock.elapsedTime - startTimeRef.current;
    let t = Math.min(elapsed / duration, 1);

    if (loop && t >= 1) {
      startTimeRef.current = state.clock.elapsedTime;
      t = 0;
    }

    const easedT = easing(t);
    callback(easedT);
  });
}

// Usage
function AnimatedBox() {
  const meshRef = useRef<Mesh>(null);

  useAnimation((t) => {
    if (meshRef.current) {
      meshRef.current.position.y = Math.sin(t * Math.PI * 2) * 2;
    }
  }, { duration: 2, loop: true });

  return (
    <mesh ref={meshRef}>
      <boxGeometry />
      <meshStandardMaterial />
    </mesh>
  );
}
```

```typescript
// hooks/useKeyboard.ts
import { useEffect, useState } from 'react';

export function useKeyboard() {
  const [keys, setKeys] = useState<Set<string>>(new Set());

  useEffect(() => {
    const handleKeyDown = (e: KeyboardEvent) => {
      setKeys((prev) => new Set(prev).add(e.key.toLowerCase()));
    };

    const handleKeyUp = (e: KeyboardEvent) => {
      setKeys((prev) => {
        const next = new Set(prev);
        next.delete(e.key.toLowerCase());
        return next;
      });
    };

    window.addEventListener('keydown', handleKeyDown);
    window.addEventListener('keyup', handleKeyUp);

    return () => {
      window.removeEventListener('keydown', handleKeyDown);
      window.removeEventListener('keyup', handleKeyUp);
    };
  }, []);

  return {
    keys,
    isPressed: (key: string) => keys.has(key.toLowerCase()),
  };
}
```

```typescript
// hooks/useFollowTarget.ts
import { useRef } from 'react';
import { useFrame } from '@react-three/fiber';
import { Vector3, Object3D } from 'three';

export function useFollowTarget(
  target: Object3D | null,
  offset: Vector3 = new Vector3(0, 2, 5),
  smoothness: number = 0.1
) {
  const currentPos = useRef(new Vector3());

  useFrame((state) => {
    if (!target) return;

    const camera = state.camera;
    const targetPos = target.position.clone().add(offset);

    currentPos.current.lerp(targetPos, smoothness);
    camera.position.copy(currentPos.current);
    camera.lookAt(target.position);
  });
}
```

### 6. Higher-Order Components

```typescript
// components/withPhysics.tsx
import { ComponentType } from 'react';
import { useFrame } from '@react-three/fiber';

interface WithPhysicsProps {
  velocity?: [number, number, number];
  gravity?: number;
}

export function withPhysics<P extends object>(
  Component: ComponentType<P>
) {
  return function PhysicsComponent(props: P & WithPhysicsProps) {
    const { velocity = [0, 0, 0], gravity = -9.81, ...componentProps } = props;

    // Physics logic here
    useFrame((state, delta) => {
      // Apply gravity, velocity, etc.
    });

    return <Component {...(componentProps as P)} />;
  };
}

// Usage
const PhysicsBox = withPhysics(Box);

function Scene() {
  return <PhysicsBox velocity={[1, 5, 0]} gravity={-9.81} color="red" />;
}
```

### 7. Performance Optimization

```typescript
// components/OptimizedMesh.tsx
import { memo, useMemo } from 'react';
import * as THREE from 'three';

interface OptimizedMeshProps {
  position: [number, number, number];
  color: string;
  geometryArgs?: [number, number, number];
}

export const OptimizedMesh = memo(function OptimizedMesh({
  position,
  color,
  geometryArgs = [1, 1, 1],
}: OptimizedMeshProps) {
  // Memoize geometry
  const geometry = useMemo(
    () => new THREE.BoxGeometry(...geometryArgs),
    [geometryArgs]
  );

  // Memoize material
  const material = useMemo(
    () => new THREE.MeshStandardMaterial({ color }),
    [color]
  );

  return (
    <mesh position={position} geometry={geometry} material={material} />
  );
});
```

### 8. Instanced Components

```typescript
// components/InstancedBoxes.tsx
import { useRef, useMemo } from 'react';
import { useFrame } from '@react-three/fiber';
import { InstancedMesh, Object3D } from 'three';

interface InstancedBoxesProps {
  count: number;
}

export function InstancedBoxes({ count }: InstancedBoxesProps) {
  const meshRef = useRef<InstancedMesh>(null);

  const dummy = useMemo(() => new Object3D(), []);

  // Initialize instance transforms
  useMemo(() => {
    if (!meshRef.current) return;

    for (let i = 0; i < count; i++) {
      dummy.position.set(
        (Math.random() - 0.5) * 20,
        (Math.random() - 0.5) * 20,
        (Math.random() - 0.5) * 20
      );
      dummy.rotation.set(
        Math.random() * Math.PI,
        Math.random() * Math.PI,
        Math.random() * Math.PI
      );
      dummy.updateMatrix();
      meshRef.current.setMatrixAt(i, dummy.matrix);
    }
    meshRef.current.instanceMatrix.needsUpdate = true;
  }, [count, dummy]);

  // Animate instances
  useFrame((state) => {
    if (!meshRef.current) return;

    for (let i = 0; i < count; i++) {
      meshRef.current.getMatrixAt(i, dummy.matrix);
      dummy.matrix.decompose(dummy.position, dummy.quaternion, dummy.scale);
      dummy.rotation.y += 0.01;
      dummy.updateMatrix();
      meshRef.current.setMatrixAt(i, dummy.matrix);
    }
    meshRef.current.instanceMatrix.needsUpdate = true;
  });

  return (
    <instancedMesh ref={meshRef} args={[undefined, undefined, count]}>
      <boxGeometry />
      <meshStandardMaterial />
    </instancedMesh>
  );
}
```

### 9. Conditional Rendering

```typescript
// components/ConditionalRender.tsx
interface ConditionalRenderProps {
  condition: boolean;
  fallback?: JSX.Element;
  children: JSX.Element;
}

export function ConditionalRender({
  condition,
  fallback = null,
  children,
}: ConditionalRenderProps) {
  return condition ? children : fallback;
}

// Usage
function Scene() {
  const [showPlayer, setShowPlayer] = useState(true);

  return (
    <>
      <ConditionalRender
        condition={showPlayer}
        fallback={<Placeholder />}
      >
        <Player />
      </ConditionalRender>
    </>
  );
}
```

## Usage Examples

```typescript
// App.tsx
import { Canvas } from '@react-three/fiber';
import { Scene } from './components/Scene';
import { Player } from './components/Player';
import { InstancedBoxes } from './components/InstancedBoxes';

export default function App() {
  return (
    <Canvas shadows camera={{ position: [0, 5, 10], fov: 75 }}>
      <Scene environment="sunset" enableControls>
        <Player position={[0, 1, 0]} color="blue" />
        <InstancedBoxes count={100} />
      </Scene>
    </Canvas>
  );
}
```

## Checklist

- [ ] Create reusable component library
- [ ] Use TypeScript for all props
- [ ] Implement React.memo for expensive components
- [ ] Use useMemo for geometries and materials
- [ ] Create custom hooks for common patterns
- [ ] Implement compound components for complex objects
- [ ] Use instancedMesh for repeated objects (100+)
- [ ] Add proper TypeScript types for all components
- [ ] Test components in isolation
- [ ] Document props and usage
- [ ] Implement error boundaries
- [ ] Use Suspense for loading states

## Common Pitfalls

1. **Creating geometries in render**: Use useMemo
2. **Not using memo**: Unnecessary re-renders
3. **Imperative Three.js code**: Keep it declarative
4. **Missing cleanup**: R3F handles this automatically
5. **Props drilling**: Use context or state management
6. **Not using refs properly**: Use useRef for Three.js objects

## Performance Tips

- Use `React.memo` for components that rarely change
- Memoize geometries and materials with `useMemo`
- Use `InstancedMesh` for 100+ identical objects
- Implement LOD with conditional rendering
- Use `useFrame` selectively (not in every component)
- Leverage Suspense for progressive loading
- Use `<Instances>` from drei for even better instancing
- Profile with React DevTools

## Related Skills

- `react-three-fiber-setup` - R3F project setup
- `r3f-performance` - Performance optimization
- `r3f-state-management` - State management patterns
- `r3f-ecs-integration` - ECS integration


## Skill: `r3f-ecs-integration`
*Source: GameStudio-main*

# R3F ECS Integration

## When to Use

Use this skill when:
- Building complex games with R3F and ECS
- Managing many game entities efficiently
- Separating data (ECS) from presentation (React)
- Optimizing React Three Fiber performance
- Creating data-driven game architectures

## Core Principles

1. **ECS for Logic**: Use ECS for game state and systems
2. **React for Rendering**: Use R3F components for 3D presentation
3. **Unidirectional Flow**: ECS → React, not React → ECS
4. **Minimal Re-renders**: Update ECS data without triggering React
5. **Sync Strategy**: Batch updates from ECS to React

## Implementation

### 1. ECS React Context

```typescript
// contexts/ECSContext.tsx
import React, { createContext, useContext, useEffect, useRef } from 'react';
import { World } from '../ecs/World';
import { EntityManager } from '../ecs/EntityManager';
import { ComponentManager } from '../ecs/ComponentManager';

interface ECSContextValue {
  world: World;
  entityManager: EntityManager;
  componentManager: ComponentManager;
}

const ECSContext = createContext<ECSContextValue | null>(null);

export function ECSProvider({ children }: { children: React.ReactNode }) {
  const worldRef = useRef<World>();

  if (!worldRef.current) {
    worldRef.current = new World();
  }

  useEffect(() => {
    return () => {
      worldRef.current?.clear();
    };
  }, []);

  const value: ECSContextValue = {
    world: worldRef.current,
    entityManager: worldRef.current.getEntityManager(),
    componentManager: worldRef.current.getComponentManager(),
  };

  return <ECSContext.Provider value={value}>{children}</ECSContext.Provider>;
}

export function useECS(): ECSContextValue {
  const context = useContext(ECSContext);
  if (!context) {
    throw new Error('useECS must be used within ECSProvider');
  }
  return context;
}

export function useWorld(): World {
  return useECS().world;
}
```

### 2. ECS-Driven Rendering

```typescript
// components/EntityRenderer.tsx
import { useEffect, useState } from 'react';
import { useFrame } from '@react-three/fiber';
import { useECS } from '../contexts/ECSContext';
import { Transform, Renderable } from '../ecs/components';
import { EntityId } from '../ecs/types';

interface EntityRendererProps {
  entity: EntityId;
}

export function EntityRenderer({ entity }: EntityRendererProps) {
  const { componentManager } = useECS();
  const [, forceUpdate] = useState({});

  // Get components
  const transform = componentManager.get(entity, Transform);
  const renderable = componentManager.get(entity, Renderable);

  if (!transform || !renderable || !renderable.visible) {
    return null;
  }

  // Update mesh position from transform component
  useFrame(() => {
    if (renderable.mesh) {
      renderable.mesh.position.set(transform.x, transform.y, transform.z);
      renderable.mesh.rotation.y = transform.rotation;
      renderable.mesh.scale.setScalar(transform.scale);
    }
  });

  return <primitive object={renderable.mesh} />;
}
```

### 3. Entity Collection Renderer

```typescript
// components/EntityCollection.tsx
import { useEffect, useState } from 'react';
import { useECS } from '../contexts/ECSContext';
import { EntityRenderer } from './EntityRenderer';
import { Renderable, Transform } from '../ecs/components';
import { EntityId } from '../ecs/types';

export function EntityCollection() {
  const { componentManager, entityManager } = useECS();
  const [entities, setEntities] = useState<EntityId[]>([]);

  useEffect(() => {
    // Find all entities with Transform and Renderable components
    const updateEntities = () => {
      const renderables: EntityId[] = [];

      for (const entity of entityManager.getAll()) {
        if (
          componentManager.has(entity, Transform) &&
          componentManager.has(entity, Renderable)
        ) {
          renderables.push(entity);
        }
      }

      setEntities(renderables);
    };

    // Initial update
    updateEntities();

    // Poll for changes (or use event system)
    const interval = setInterval(updateEntities, 100);

    return () => clearInterval(interval);
  }, [componentManager, entityManager]);

  return (
    <>
      {entities.map(entity => (
        <EntityRenderer key={entity} entity={entity} />
      ))}
    </>
  );
}
```

### 4. ECS Game Loop Integration

```typescript
// components/ECSGameLoop.tsx
import { useFrame } from '@react-three/fiber';
import { useWorld } from '../contexts/ECSContext';

export function ECSGameLoop() {
  const world = useWorld();

  useFrame((_, delta) => {
    // Update all ECS systems
    world.update(delta);
  });

  return null; // This component doesn't render anything
}
```

### 5. Hooks for ECS Interaction

```typescript
// hooks/useEntity.ts
import { useEffect, useState } from 'react';
import { useECS } from '../contexts/ECSContext';
import { EntityId } from '../ecs/types';
import { ComponentClass, Component } from '../ecs/Component';

export function useEntity<T extends Component>(
  entity: EntityId,
  componentType: ComponentClass<T>
): T | undefined {
  const { componentManager } = useECS();
  const [component, setComponent] = useState<T | undefined>(() =>
    componentManager.get(entity, componentType)
  );

  useEffect(() => {
    // Poll for updates (or use event-based approach)
    const interval = setInterval(() => {
      const updated = componentManager.get(entity, componentType);
      if (updated !== component) {
        setComponent(updated);
      }
    }, 16); // ~60fps polling

    return () => clearInterval(interval);
  }, [entity, componentType, componentManager, component]);

  return component;
}
```

```typescript
// hooks/useCreateEntity.ts
import { useCallback } from 'react';
import { useECS } from '../contexts/ECSContext';
import { EntityId } from '../ecs/types';
import * as THREE from 'three';
import { Transform, Renderable, Velocity } from '../ecs/components';

export function useCreateEntity() {
  const { world } = useECS();

  const createPlayer = useCallback((position: THREE.Vector3) => {
    const entity = world.createEntity();

    // Add components
    world.addComponent(entity, Transform, new Transform(position.x, position.y, position.z));
    world.addComponent(entity, Velocity, new Velocity(0, 0, 0));

    // Create Three.js mesh
    const geometry = new THREE.BoxGeometry(1, 1, 1);
    const material = new THREE.MeshStandardMaterial({ color: 0x00ff00 });
    const mesh = new THREE.Mesh(geometry, material);

    world.addComponent(entity, Renderable, new Renderable(mesh, true));

    return entity;
  }, [world]);

  const createEnemy = useCallback((position: THREE.Vector3) => {
    const entity = world.createEntity();

    world.addComponent(entity, Transform, new Transform(position.x, position.y, position.z));
    world.addComponent(entity, Velocity, new Velocity(0, 0, 0));

    const geometry = new THREE.BoxGeometry(1, 1, 1);
    const material = new THREE.MeshStandardMaterial({ color: 0xff0000 });
    const mesh = new THREE.Mesh(geometry, material);

    world.addComponent(entity, Renderable, new Renderable(mesh, true));

    return entity;
  }, [world]);

  return { createPlayer, createEnemy };
}
```

### 6. Event System Integration

```typescript
// ecs/EventBus.ts
export type GameEvent =
  | { type: 'entityCreated'; entity: EntityId }
  | { type: 'entityDestroyed'; entity: EntityId }
  | { type: 'componentAdded'; entity: EntityId; component: string }
  | { type: 'componentRemoved'; entity: EntityId; component: string };

export class EventBus {
  private listeners = new Map<GameEvent['type'], Set<(event: GameEvent) => void>>();

  on<T extends GameEvent['type']>(
    type: T,
    callback: (event: Extract<GameEvent, { type: T }>) => void
  ): () => void {
    if (!this.listeners.has(type)) {
      this.listeners.set(type, new Set());
    }

    this.listeners.get(type)!.add(callback as any);

    return () => {
      this.listeners.get(type)?.delete(callback as any);
    };
  }

  emit<T extends GameEvent>(event: T): void {
    const listeners = this.listeners.get(event.type);
    if (listeners) {
      listeners.forEach(callback => callback(event));
    }
  }
}
```

```typescript
// hooks/useECSEvent.ts
import { useEffect } from 'react';
import { useWorld } from '../contexts/ECSContext';
import { GameEvent } from '../ecs/EventBus';

export function useECSEvent<T extends GameEvent['type']>(
  type: T,
  callback: (event: Extract<GameEvent, { type: T }>) => void
) {
  const world = useWorld();

  useEffect(() => {
    const eventBus = world.getEventBus();
    const unsubscribe = eventBus.on(type, callback);
    return unsubscribe;
  }, [world, type, callback]);
}
```

### 7. Complete Game Setup

```typescript
// Game.tsx
import { Canvas } from '@react-three/fiber';
import { ECSProvider } from './contexts/ECSContext';
import { ECSGameLoop } from './components/ECSGameLoop';
import { EntityCollection } from './components/EntityCollection';
import { GameSetup } from './components/GameSetup';

export function Game() {
  return (
    <ECSProvider>
      <Canvas
        camera={{ position: [0, 10, 20], fov: 75 }}
        shadows
        gl={{ powerPreference: 'high-performance' }}
      >
        {/* ECS Game Loop */}
        <ECSGameLoop />

        {/* Render all entities */}
        <EntityCollection />

        {/* Setup game (spawns entities, etc.) */}
        <GameSetup />

        {/* Lighting */}
        <ambientLight intensity={0.5} />
        <directionalLight position={[5, 10, 5]} intensity={0.8} castShadow />

        {/* Ground */}
        <mesh rotation={[-Math.PI / 2, 0, 0]} receiveShadow>
          <planeGeometry args={[100, 100]} />
          <meshStandardMaterial color="#333" />
        </mesh>
      </Canvas>
    </ECSProvider>
  );
}
```

```typescript
// components/GameSetup.tsx
import { useEffect } from 'react';
import { useCreateEntity } from '../hooks/useCreateEntity';
import { useWorld } from '../contexts/ECSContext';
import { MovementSystem } from '../ecs/systems/MovementSystem';
import * as THREE from 'three';

export function GameSetup() {
  const { createPlayer, createEnemy } = useCreateEntity();
  const world = useWorld();

  useEffect(() => {
    // Initialize systems
    const movementSystem = new MovementSystem(
      world.getEntityManager(),
      world.getComponentManager()
    );
    world.addSystem(movementSystem);

    // Spawn entities
    createPlayer(new THREE.Vector3(0, 1, 0));
    createEnemy(new THREE.Vector3(5, 1, 5));
    createEnemy(new THREE.Vector3(-5, 1, -5));

    return () => {
      // Cleanup handled by ECSProvider
    };
  }, [createPlayer, createEnemy, world]);

  return null;
}
```

## Usage Examples

```typescript
// Using ECS within React components
function PlayerController() {
  const world = useWorld();
  const { createPlayer } = useCreateEntity();

  const handleSpawn = () => {
    const player = createPlayer(new THREE.Vector3(0, 1, 0));
    console.log('Spawned player:', player);
  };

  return <button onClick={handleSpawn}>Spawn Player</button>;
}

// Listening to ECS events
function EntityCounter() {
  const [count, setCount] = useState(0);

  useECSEvent('entityCreated', () => {
    setCount(c => c + 1);
  });

  useECSEvent('entityDestroyed', () => {
    setCount(c => c - 1);
  });

  return <div>Entities: {count}</div>;
}
```

## Checklist

- [ ] Set up ECS context provider
- [ ] Create ECS game loop component
- [ ] Implement entity collection renderer
- [ ] Add hooks for ECS interaction
- [ ] Set up event system for React updates
- [ ] Create entity factory hooks
- [ ] Implement component sync strategy
- [ ] Test performance with many entities (1000+)
- [ ] Add error boundaries
- [ ] Document ECS-React data flow
- [ ] Profile render performance
- [ ] Optimize re-render frequency

## Common Pitfalls

1. **Too many re-renders**: Poll less frequently or use events
2. **Direct DOM manipulation**: Use ECS data, let React render
3. **React state in ECS**: Keep ECS pure, React for UI only
4. **Syncing on every frame**: Batch updates, use dirty flags
5. **Not cleaning up entities**: Dispose Three.js objects
6. **Complex component hierarchies**: Flatten where possible

## Performance Tips

- Update ECS every frame, sync to React less frequently (100ms)
- Use `useMemo` and `useCallback` for stable references
- Implement dirty flags to track changed entities
- Use `React.memo` for EntityRenderer component
- Batch entity creation/destruction
- Use InstancedMesh for many similar entities
- Profile with React DevTools Profiler
- Keep component count reasonable (<1000 for 60fps)

## Related Skills

- `ecs-architecture` - Core ECS implementation
- `ecs-system-patterns` - System optimization
- `r3f-component-patterns` - React patterns
- `ecs-events` - Event-driven architecture


## Skill: `r3f-mobile-patterns`
*Source: GameStudio-main*

# React Three Fiber Mobile Patterns

## When to Use

Use this skill when:
- Building mobile-first R3F games
- Implementing touch-based 3D controls
- Adapting quality for mobile devices
- Optimizing battery life
- Creating responsive 3D layouts

## Core Principles

1. **Mobile First**: Design for mobile, enhance for desktop
2. **Touch Optimized**: Gestures over mouse events
3. **Adaptive Quality**: Scale based on device capabilities
4. **Battery Aware**: Reduce work when battery is low
5. **Responsive**: Adapt to screen size and orientation
6. **Progressive Enhancement**: Core experience on all devices

## Implementation

### 1. Device Detection Hook

```typescript
// hooks/useDeviceCapabilities.ts
import { useState, useEffect } from 'react';

export interface DeviceCapabilities {
  isMobile: boolean;
  isTablet: boolean;
  isLowEnd: boolean;
  hasTouchScreen: boolean;
  pixelRatio: number;
  gpuTier: 'low' | 'medium' | 'high';
  maxTextureSize: number;
  screenWidth: number;
  screenHeight: number;
  orientation: 'portrait' | 'landscape';
  batteryLevel?: number;
  isCharging?: boolean;
}

export function useDeviceCapabilities(): DeviceCapabilities {
  const [capabilities, setCapabilities] = useState<DeviceCapabilities>(() => ({
    isMobile: /iPhone|iPad|iPod|Android/i.test(navigator.userAgent),
    isTablet: /iPad|Android/i.test(navigator.userAgent) && window.innerWidth >= 768,
    isLowEnd: navigator.hardwareConcurrency ? navigator.hardwareConcurrency <= 4 : true,
    hasTouchScreen: 'ontouchstart' in window || navigator.maxTouchPoints > 0,
    pixelRatio: Math.min(window.devicePixelRatio || 1, 2),
    gpuTier: 'medium',
    maxTextureSize: 2048,
    screenWidth: window.innerWidth,
    screenHeight: window.innerHeight,
    orientation: window.innerWidth > window.innerHeight ? 'landscape' : 'portrait',
  }));

  useEffect(() => {
    // Detect GPU tier (simplified)
    const canvas = document.createElement('canvas');
    const gl = canvas.getContext('webgl') || canvas.getContext('experimental-webgl');

    if (gl) {
      const debugInfo = gl.getExtension('WEBGL_debug_renderer_info');
      const renderer = debugInfo
        ? gl.getParameter(debugInfo.UNMASKED_RENDERER_WEBGL)
        : '';

      const maxTexSize = gl.getParameter(gl.MAX_TEXTURE_SIZE);

      let gpuTier: 'low' | 'medium' | 'high' = 'medium';

      if (/Mali-4|Adreno \(TM\) 3|PowerVR SGX/i.test(renderer)) {
        gpuTier = 'low';
      } else if (/Apple A1[2-9]|Adreno \(TM\) [67]|Mali-G7/i.test(renderer)) {
        gpuTier = 'high';
      }

      setCapabilities((prev) => ({
        ...prev,
        gpuTier,
        maxTextureSize: maxTexSize,
      }));
    }

    // Battery API
    if ('getBattery' in navigator) {
      (navigator as any).getBattery().then((battery: any) => {
        const updateBattery = () => {
          setCapabilities((prev) => ({
            ...prev,
            batteryLevel: battery.level,
            isCharging: battery.charging,
          }));
        };

        updateBattery();
        battery.addEventListener('levelchange', updateBattery);
        battery.addEventListener('chargingchange', updateBattery);
      });
    }

    // Orientation changes
    const handleResize = () => {
      setCapabilities((prev) => ({
        ...prev,
        screenWidth: window.innerWidth,
        screenHeight: window.innerHeight,
        orientation: window.innerWidth > window.innerHeight ? 'landscape' : 'portrait',
      }));
    };

    window.addEventListener('resize', handleResize);
    window.addEventListener('orientationchange', handleResize);

    return () => {
      window.removeEventListener('resize', handleResize);
      window.removeEventListener('orientationchange', handleResize);
    };
  }, []);

  return capabilities;
}
```

### 2. Adaptive Canvas

```typescript
// components/AdaptiveMobileCanvas.tsx
import { Canvas } from '@react-three/fiber';
import { ReactNode, useMemo } from 'react';
import { useDeviceCapabilities } from '../hooks/useDeviceCapabilities';

interface AdaptiveMobileCanvasProps {
  children: ReactNode;
}

export function AdaptiveMobileCanvas({ children }: AdaptiveMobileCanvasProps) {
  const device = useDeviceCapabilities();

  const canvasConfig = useMemo(() => {
    const baseConfig = {
      dpr: device.pixelRatio,
      performance: { min: 0.5 },
      gl: {
        powerPreference: 'high-performance' as const,
        antialias: false,
        stencil: false,
        depth: true,
      },
      shadows: false,
      camera: {
        fov: 75,
        near: 0.1,
        far: 1000,
      },
    };

    // Low-end devices
    if (device.gpuTier === 'low' || device.isLowEnd) {
      return {
        ...baseConfig,
        dpr: 1,
        performance: { min: 0.3 },
        gl: {
          ...baseConfig.gl,
          powerPreference: 'low-power' as const,
        },
      };
    }

    // High-end devices
    if (device.gpuTier === 'high') {
      return {
        ...baseConfig,
        dpr: Math.min(device.pixelRatio, 2),
        gl: {
          ...baseConfig.gl,
          antialias: true,
        },
        shadows: true,
      };
    }

    // Battery saving mode
    if (device.batteryLevel !== undefined && device.batteryLevel < 0.2 && !device.isCharging) {
      return {
        ...baseConfig,
        dpr: 1,
        performance: { min: 0.2 },
        gl: {
          ...baseConfig.gl,
          powerPreference: 'low-power' as const,
        },
      };
    }

    return baseConfig;
  }, [device]);

  return (
    <Canvas {...canvasConfig} style={{ touchAction: 'none' }}>
      {children}
    </Canvas>
  );
}
```

### 3. Touch Controls Component

```typescript
// components/TouchControls.tsx
import { useThree, useFrame } from '@react-three/fiber';
import { useEffect, useRef, useState } from 'react';
import { Vector2, Vector3 } from 'three';

interface TouchControlsProps {
  speed?: number;
  lookSensitivity?: number;
  onMove?: (direction: Vector3) => void;
}

export function TouchControls({
  speed = 5,
  lookSensitivity = 0.002,
  onMove,
}: TouchControlsProps) {
  const { camera, gl } = useThree();
  const [touches, setTouches] = useState<Map<number, Vector2>>(new Map());
  const moveDirection = useRef(new Vector3());

  useEffect(() => {
    const canvas = gl.domElement;

    const handleTouchStart = (e: TouchEvent) => {
      e.preventDefault();
      const newTouches = new Map(touches);

      for (let i = 0; i < e.changedTouches.length; i++) {
        const touch = e.changedTouches[i];
        newTouches.set(touch.identifier, new Vector2(touch.clientX, touch.clientY));
      }

      setTouches(newTouches);
    };

    const handleTouchMove = (e: TouchEvent) => {
      e.preventDefault();
      const newTouches = new Map(touches);

      for (let i = 0; i < e.changedTouches.length; i++) {
        const touch = e.changedTouches[i];
        const prevPos = newTouches.get(touch.identifier);

        if (prevPos) {
          const currentPos = new Vector2(touch.clientX, touch.clientY);
          const delta = currentPos.clone().sub(prevPos);

          // Left side = movement, right side = look
          if (touch.clientX < window.innerWidth / 2) {
            // Movement control
            const normalizedDelta = new Vector2(
              delta.x / window.innerWidth,
              delta.y / window.innerHeight
            );

            moveDirection.current.set(
              normalizedDelta.x * speed,
              0,
              -normalizedDelta.y * speed
            );
          } else {
            // Look control
            camera.rotation.y -= delta.x * lookSensitivity;
            camera.rotation.x -= delta.y * lookSensitivity;
            camera.rotation.x = Math.max(
              -Math.PI / 2,
              Math.min(Math.PI / 2, camera.rotation.x)
            );
          }

          newTouches.set(touch.identifier, currentPos);
        }
      }

      setTouches(newTouches);
    };

    const handleTouchEnd = (e: TouchEvent) => {
      e.preventDefault();
      const newTouches = new Map(touches);

      for (let i = 0; i < e.changedTouches.length; i++) {
        newTouches.delete(e.changedTouches[i].identifier);
      }

      setTouches(newTouches);
      moveDirection.current.set(0, 0, 0);
    };

    canvas.addEventListener('touchstart', handleTouchStart, { passive: false });
    canvas.addEventListener('touchmove', handleTouchMove, { passive: false });
    canvas.addEventListener('touchend', handleTouchEnd, { passive: false });
    canvas.addEventListener('touchcancel', handleTouchEnd, { passive: false });

    return () => {
      canvas.removeEventListener('touchstart', handleTouchStart);
      canvas.removeEventListener('touchmove', handleTouchMove);
      canvas.removeEventListener('touchend', handleTouchEnd);
      canvas.removeEventListener('touchcancel', handleTouchEnd);
    };
  }, [camera, gl, lookSensitivity, speed, touches]);

  useFrame(() => {
    if (onMove && moveDirection.current.length() > 0) {
      onMove(moveDirection.current.clone());
    }
  });

  return null;
}
```

### 4. Virtual Joystick

```typescript
// components/VirtualJoystick.tsx
import { useEffect, useRef, useState } from 'react';
import { Vector2 } from 'three';

interface VirtualJoystickProps {
  position?: 'left' | 'right';
  maxDistance?: number;
  onMove?: (direction: Vector2) => void;
}

export function VirtualJoystick({
  position = 'left',
  maxDistance = 50,
  onMove,
}: VirtualJoystickProps) {
  const [active, setActive] = useState(false);
  const [basePos, setBasePos] = useState<Vector2>(new Vector2());
  const [stickPos, setStickPos] = useState<Vector2>(new Vector2());
  const containerRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    if (!containerRef.current) return;

    const handleTouchStart = (e: TouchEvent) => {
      const touch = e.touches[0];
      const rect = containerRef.current!.getBoundingClientRect();

      const base = new Vector2(
        touch.clientX - rect.left,
        touch.clientY - rect.top
      );

      setBasePos(base);
      setStickPos(base);
      setActive(true);
    };

    const handleTouchMove = (e: TouchEvent) => {
      if (!active) return;

      const touch = e.touches[0];
      const rect = containerRef.current!.getBoundingClientRect();

      const current = new Vector2(
        touch.clientX - rect.left,
        touch.clientY - rect.top
      );

      const delta = current.clone().sub(basePos);
      const distance = delta.length();

      if (distance > maxDistance) {
        delta.normalize().multiplyScalar(maxDistance);
      }

      setStickPos(basePos.clone().add(delta));

      if (onMove) {
        const normalized = delta.clone().divideScalar(maxDistance);
        onMove(normalized);
      }
    };

    const handleTouchEnd = () => {
      setActive(false);
      setStickPos(basePos);
      if (onMove) {
        onMove(new Vector2(0, 0));
      }
    };

    const container = containerRef.current;
    container.addEventListener('touchstart', handleTouchStart);
    window.addEventListener('touchmove', handleTouchMove);
    window.addEventListener('touchend', handleTouchEnd);

    return () => {
      container.removeEventListener('touchstart', handleTouchStart);
      window.removeEventListener('touchmove', handleTouchMove);
      window.removeEventListener('touchend', handleTouchEnd);
    };
  }, [active, basePos, maxDistance, onMove]);

  return (
    <div
      ref={containerRef}
      style={{
        position: 'fixed',
        bottom: '20px',
        [position]: '20px',
        width: '150px',
        height: '150px',
        pointerEvents: 'auto',
      }}
    >
      {active && (
        <>
          {/* Base */}
          <div
            style={{
              position: 'absolute',
              left: `${basePos.x - 75}px`,
              top: `${basePos.y - 75}px`,
              width: '150px',
              height: '150px',
              borderRadius: '50%',
              backgroundColor: 'rgba(255, 255, 255, 0.1)',
              border: '2px solid rgba(255, 255, 255, 0.3)',
            }}
          />

          {/* Stick */}
          <div
            style={{
              position: 'absolute',
              left: `${stickPos.x - 25}px`,
              top: `${stickPos.y - 25}px`,
              width: '50px',
              height: '50px',
              borderRadius: '50%',
              backgroundColor: 'rgba(255, 255, 255, 0.5)',
              border: '2px solid rgba(255, 255, 255, 0.8)',
            }}
          />
        </>
      )}
    </div>
  );
}
```

### 5. Responsive Layout Hook

```typescript
// hooks/useResponsiveLayout.ts
import { useState, useEffect } from 'react';

export type Breakpoint = 'xs' | 'sm' | 'md' | 'lg' | 'xl';

export interface ResponsiveConfig {
  breakpoint: Breakpoint;
  isMobile: boolean;
  isTablet: boolean;
  isDesktop: boolean;
  orientation: 'portrait' | 'landscape';
  width: number;
  height: number;
}

export function useResponsiveLayout(): ResponsiveConfig {
  const [config, setConfig] = useState<ResponsiveConfig>(() => {
    const width = window.innerWidth;
    const height = window.innerHeight;

    let breakpoint: Breakpoint = 'md';
    if (width < 640) breakpoint = 'xs';
    else if (width < 768) breakpoint = 'sm';
    else if (width < 1024) breakpoint = 'md';
    else if (width < 1280) breakpoint = 'lg';
    else breakpoint = 'xl';

    return {
      breakpoint,
      isMobile: width < 768,
      isTablet: width >= 768 && width < 1024,
      isDesktop: width >= 1024,
      orientation: width > height ? 'landscape' : 'portrait',
      width,
      height,
    };
  });

  useEffect(() => {
    const handleResize = () => {
      const width = window.innerWidth;
      const height = window.innerHeight;

      let breakpoint: Breakpoint = 'md';
      if (width < 640) breakpoint = 'xs';
      else if (width < 768) breakpoint = 'sm';
      else if (width < 1024) breakpoint = 'md';
      else if (width < 1280) breakpoint = 'lg';
      else breakpoint = 'xl';

      setConfig({
        breakpoint,
        isMobile: width < 768,
        isTablet: width >= 768 && width < 1024,
        isDesktop: width >= 1024,
        orientation: width > height ? 'landscape' : 'portrait',
        width,
        height,
      });
    };

    window.addEventListener('resize', handleResize);
    window.addEventListener('orientationchange', handleResize);

    return () => {
      window.removeEventListener('resize', handleResize);
      window.removeEventListener('orientationchange', handleResize);
    };
  }, []);

  return config;
}
```

### 6. Battery-Aware Quality

```typescript
// hooks/useBatteryQuality.ts
import { useState, useEffect } from 'react';

export type QualityLevel = 'low' | 'medium' | 'high';

export function useBatteryQuality(): QualityLevel {
  const [quality, setQuality] = useState<QualityLevel>('high');

  useEffect(() => {
    if (!('getBattery' in navigator)) {
      return;
    }

    (navigator as any).getBattery().then((battery: any) => {
      const updateQuality = () => {
        const level = battery.level;
        const charging = battery.charging;

        if (charging) {
          setQuality('high');
        } else if (level < 0.15) {
          setQuality('low');
        } else if (level < 0.30) {
          setQuality('medium');
        } else {
          setQuality('high');
        }
      };

      updateQuality();
      battery.addEventListener('levelchange', updateQuality);
      battery.addEventListener('chargingchange', updateQuality);
    });
  }, []);

  return quality;
}
```

### 7. Complete Mobile Game Setup

```typescript
// App.tsx
import { Suspense } from 'react';
import { AdaptiveMobileCanvas } from './components/AdaptiveMobileCanvas';
import { TouchControls } from './components/TouchControls';
import { VirtualJoystick } from './components/VirtualJoystick';
import { useDeviceCapabilities } from './hooks/useDeviceCapabilities';
import { useResponsiveLayout } from './hooks/useResponsiveLayout';
import { Vector2, Vector3 } from 'three';

export default function MobileGame() {
  const device = useDeviceCapabilities();
  const layout = useResponsiveLayout();

  const handleJoystickMove = (direction: Vector2) => {
    console.log('Joystick:', direction);
    // Move player based on joystick input
  };

  const handleCameraMove = (direction: Vector3) => {
    console.log('Camera move:', direction);
    // Move camera/player
  };

  return (
    <div style={{ width: '100vw', height: '100vh', position: 'relative' }}>
      <AdaptiveMobileCanvas>
        <Suspense fallback={null}>
          {/* Scene */}
          <ambientLight intensity={0.5} />
          <directionalLight position={[10, 10, 5]} intensity={0.8} />

          {/* Player */}
          <mesh position={[0, 1, 0]}>
            <boxGeometry />
            <meshStandardMaterial color="hotpink" />
          </mesh>

          {/* Touch controls */}
          {device.hasTouchScreen && (
            <TouchControls speed={5} onMove={handleCameraMove} />
          )}
        </Suspense>
      </AdaptiveMobileCanvas>

      {/* UI Overlay */}
      {device.hasTouchScreen && layout.isMobile && (
        <>
          <VirtualJoystick position="left" onMove={handleJoystickMove} />

          <div
            style={{
              position: 'fixed',
              top: '10px',
              right: '10px',
              color: 'white',
              fontFamily: 'monospace',
              fontSize: '12px',
              background: 'rgba(0, 0, 0, 0.5)',
              padding: '10px',
              borderRadius: '5px',
            }}
          >
            <div>Device: {device.isMobile ? 'Mobile' : 'Desktop'}</div>
            <div>GPU: {device.gpuTier}</div>
            <div>Orientation: {layout.orientation}</div>
            {device.batteryLevel !== undefined && (
              <div>Battery: {Math.round(device.batteryLevel * 100)}%</div>
            )}
          </div>
        </>
      )}
    </div>
  );
}
```

## Usage Examples

```typescript
// Example 1: Adaptive rendering based on device
import { useDeviceCapabilities } from './hooks/useDeviceCapabilities';

function AdaptiveScene() {
  const device = useDeviceCapabilities();

  return (
    <>
      {/* Show more objects on high-end devices */}
      {device.gpuTier === 'high' ? (
        <HighQualityEnvironment />
      ) : (
        <LowQualityEnvironment />
      )}

      {/* Adjust particle count */}
      <Particles count={device.gpuTier === 'low' ? 100 : 1000} />
    </>
  );
}

// Example 2: Battery-aware rendering
import { useBatteryQuality } from './hooks/useBatteryQuality';

function BatteryAwareScene() {
  const quality = useBatteryQuality();

  return (
    <Canvas
      dpr={quality === 'low' ? 1 : 2}
      shadows={quality === 'high'}
    >
      {/* Scene content */}
    </Canvas>
  );
}

// Example 3: Orientation-aware layout
import { useResponsiveLayout } from './hooks/useResponsiveLayout';

function ResponsiveUI() {
  const layout = useResponsiveLayout();

  return (
    <div
      style={{
        flexDirection: layout.orientation === 'portrait' ? 'column' : 'row',
      }}
    >
      {/* UI elements */}
    </div>
  );
}
```

## Checklist

- [ ] Install dependencies (`@react-three/fiber`, `@react-three/drei`)
- [ ] Implement device detection hook
- [ ] Set up adaptive canvas with quality scaling
- [ ] Add touch controls for camera/movement
- [ ] Implement virtual joystick for movement
- [ ] Add battery monitoring and quality adjustment
- [ ] Handle orientation changes
- [ ] Test on actual mobile devices (iOS and Android)
- [ ] Optimize for low-end devices (reduce particles, shadows, post-processing)
- [ ] Add landscape/portrait layout switching
- [ ] Implement touch gesture recognition
- [ ] Add haptic feedback (if supported)
- [ ] Test battery drain on real devices
- [ ] Verify performance on target devices (maintain 30-60 FPS)

## Common Pitfalls

1. **Testing only in browser**: Real devices behave differently
2. **Not handling orientation changes**: Layout breaks on rotate
3. **Ignoring battery status**: Drains battery too fast
4. **Touch events not preventDefault**: Page scrolls during gameplay
5. **Fixed pixel ratio**: Should adapt to device capabilities
6. **No fallback for missing APIs**: Battery API not available everywhere
7. **Not testing on low-end devices**: Performance issues on cheap phones

## Performance Tips

### Device Detection
- Cache device capabilities (don't recalculate every frame)
- Use feature detection, not user agent sniffing
- Test actual GPU performance, not just model name

### Touch Controls
- Use `touchAction: 'none'` on canvas
- Debounce/throttle touch events if needed
- Use `passive: false` for preventDefault
- Keep touch handlers lightweight

### Battery Optimization
- Reduce quality when battery < 20%
- Lower frame rate on battery saver mode
- Disable shadows, post-processing on low battery
- Use simpler shaders on low battery

### Mobile Rendering
- Cap DPR at 2 (higher wastes performance)
- Use instancing for repeated objects
- Implement LOD aggressively
- Reduce texture sizes (max 1024px for mobile)
- Limit draw calls (<100 on mobile)
- Disable antialiasing on low-end
- Use simpler materials (Lambert over Standard)

### Responsive Design
- Support both portrait and landscape
- Adjust UI based on screen size
- Use viewport units (vw, vh) for sizing
- Test on various screen sizes (phones, tablets)

## Related Skills

- `react-three-fiber-setup` - Basic R3F setup
- `r3f-performance` - General performance optimization
- `mobile-performance` - Mobile optimization strategies
- `touch-input-handling` - Touch input implementation
- `r3f-state-management` - Managing game state


## Skill: `r3f-performance`
*Source: GameStudio-main*

# React Three Fiber Performance

## When to Use

Use this skill when:
- Optimizing R3F applications for mobile
- Dealing with performance bottlenecks
- Rendering many objects (100+)
- Implementing adaptive quality
- Reducing frame drops and stuttering

## Core Principles

1. **Measure First**: Profile before optimizing
2. **React Optimization**: Prevent unnecessary re-renders
3. **Three.js Optimization**: Reduce draw calls, vertices
4. **Adaptive Quality**: Scale down on low-end devices
5. **Lazy Loading**: Load assets progressively
6. **Frame Budget**: Stay under 16ms (60fps) or 33ms (30fps)

## Implementation

### 1. React Memoization

```typescript
// components/OptimizedComponents.tsx
import { memo, useMemo, useCallback } from 'react';
import * as THREE from 'three';

// Memoize expensive components
export const MemoizedBox = memo(function Box({
  position,
  color,
}: {
  position: [number, number, number];
  color: string;
}) {
  // Memoize geometry (created once)
  const geometry = useMemo(() => new THREE.BoxGeometry(1, 1, 1), []);

  // Memoize material (recreated only when color changes)
  const material = useMemo(
    () => new THREE.MeshStandardMaterial({ color }),
    [color]
  );

  return <mesh position={position} geometry={geometry} material={material} />;
});

// Custom comparison function
export const SmartMemoBox = memo(
  function Box(props: { position: [number, number, number]; color: string }) {
    const geometry = useMemo(() => new THREE.BoxGeometry(1, 1, 1), []);
    const material = useMemo(
      () => new THREE.MeshStandardMaterial({ color: props.color }),
      [props.color]
    );

    return <mesh position={props.position} geometry={geometry} material={material} />;
  },
  (prev, next) => {
    // Only re-render if color changes (ignore position changes)
    return prev.color === next.color;
  }
);
```

### 2. Instancing for Many Objects

```typescript
// components/InstancedObjects.tsx
import { useRef, useMemo } from 'react';
import { useFrame } from '@react-three/fiber';
import { InstancedMesh, Object3D, Matrix4 } from 'three';

interface InstancedObjectsProps {
  count: number;
  spread: number;
}

export function InstancedObjects({ count, spread }: InstancedObjectsProps) {
  const meshRef = useRef<InstancedMesh>(null);

  // Initialize instances
  const { positions, rotations, matrices } = useMemo(() => {
    const positions = new Float32Array(count * 3);
    const rotations = new Float32Array(count * 3);
    const matrices: Matrix4[] = [];

    const dummy = new Object3D();

    for (let i = 0; i < count; i++) {
      // Random positions
      positions[i * 3] = (Math.random() - 0.5) * spread;
      positions[i * 3 + 1] = (Math.random() - 0.5) * spread;
      positions[i * 3 + 2] = (Math.random() - 0.5) * spread;

      // Random rotations
      rotations[i * 3] = Math.random() * Math.PI;
      rotations[i * 3 + 1] = Math.random() * Math.PI;
      rotations[i * 3 + 2] = Math.random() * Math.PI;

      // Set matrix
      dummy.position.set(
        positions[i * 3],
        positions[i * 3 + 1],
        positions[i * 3 + 2]
      );
      dummy.rotation.set(
        rotations[i * 3],
        rotations[i * 3 + 1],
        rotations[i * 3 + 2]
      );
      dummy.updateMatrix();

      matrices.push(dummy.matrix.clone());
    }

    return { positions, rotations, matrices };
  }, [count, spread]);

  // Apply matrices on mount
  useMemo(() => {
    if (!meshRef.current) return;

    matrices.forEach((matrix, i) => {
      meshRef.current!.setMatrixAt(i, matrix);
    });
    meshRef.current.instanceMatrix.needsUpdate = true;
  }, [matrices]);

  // Animate (optional - remove if static)
  useFrame((state, delta) => {
    if (!meshRef.current) return;

    const dummy = new Object3D();

    for (let i = 0; i < count; i++) {
      meshRef.current.getMatrixAt(i, dummy.matrix);
      dummy.matrix.decompose(dummy.position, dummy.quaternion, dummy.scale);

      // Rotate
      rotations[i * 3 + 1] += delta * 0.5;
      dummy.rotation.y = rotations[i * 3 + 1];

      dummy.updateMatrix();
      meshRef.current.setMatrixAt(i, dummy.matrix);
    }

    meshRef.current.instanceMatrix.needsUpdate = true;
  });

  return (
    <instancedMesh ref={meshRef} args={[undefined, undefined, count]}>
      <boxGeometry />
      <meshStandardMaterial />
    </instancedMesh>
  );
}
```

### 3. LOD (Level of Detail)

```typescript
// components/LODObject.tsx
import { useRef, useState } from 'react';
import { useFrame, useThree } from '@react-three/fiber';
import { Mesh, Vector3 } from 'three';

interface LODObjectProps {
  position: [number, number, number];
}

export function LODObject({ position }: LODObjectProps) {
  const { camera } = useThree();
  const meshRef = useRef<Mesh>(null);
  const [lod, setLOD] = useState<'high' | 'medium' | 'low'>('high');

  // Calculate LOD based on distance
  useFrame(() => {
    if (!meshRef.current) return;

    const distance = camera.position.distanceTo(
      new Vector3(...position)
    );

    if (distance < 10) {
      setLOD('high');
    } else if (distance < 30) {
      setLOD('medium');
    } else {
      setLOD('low');
    }
  });

  const geometry = {
    high: <sphereGeometry args={[1, 32, 32]} />,
    medium: <sphereGeometry args={[1, 16, 16]} />,
    low: <sphereGeometry args={[1, 8, 8]} />,
  }[lod];

  return (
    <mesh ref={meshRef} position={position}>
      {geometry}
      <meshStandardMaterial />
    </mesh>
  );
}
```

### 4. Adaptive Quality

```typescript
// components/AdaptiveCanvas.tsx
import { Canvas } from '@react-three/fiber';
import { AdaptiveDpr, AdaptiveEvents, PerformanceMonitor } from '@react-three/drei';
import { useState, ReactNode } from 'react';

interface AdaptiveCanvasProps {
  children: ReactNode;
}

export function AdaptiveCanvas({ children }: AdaptiveCanvasProps) {
  const [dpr, setDpr] = useState(1.5);

  return (
    <Canvas
      dpr={dpr}
      performance={{ min: 0.5 }}
      gl={{ powerPreference: 'high-performance' }}
    >
      {/* Automatically adjust DPR based on performance */}
      <AdaptiveDpr pixelated />

      {/* Reduce event sampling rate when performance drops */}
      <AdaptiveEvents />

      {/* Monitor performance and adjust quality */}
      <PerformanceMonitor
        onIncline={() => setDpr(2)}
        onDecline={() => setDpr(1)}
      >
        {children}
      </PerformanceMonitor>
    </Canvas>
  );
}
```

### 5. Suspense and Lazy Loading

```typescript
// components/LazyModel.tsx
import { Suspense } from 'react';
import { useGLTF, Preload } from '@react-three/drei';

function Model({ url }: { url: string }) {
  const { scene } = useGLTF(url);
  return <primitive object={scene} />;
}

export function LazyLoadedScene() {
  return (
    <Suspense fallback={<LoadingPlaceholder />}>
      <Model url="/models/heavy-model.glb" />

      {/* Preload other models in background */}
      <Preload all />
    </Suspense>
  );
}

function LoadingPlaceholder() {
  return (
    <mesh>
      <boxGeometry />
      <meshBasicMaterial color="gray" wireframe />
    </mesh>
  );
}
```

### 6. Conditional Frame Updates

```typescript
// hooks/useConditionalFrame.ts
import { useFrame } from '@react-three/fiber';
import { useRef } from 'react';

export function useConditionalFrame(
  callback: (delta: number) => void,
  condition: () => boolean,
  throttle: number = 0
) {
  const lastUpdate = useRef(0);

  useFrame((state, delta) => {
    // Skip if condition not met
    if (!condition()) return;

    // Throttle updates
    if (throttle > 0) {
      const now = state.clock.elapsedTime;
      if (now - lastUpdate.current < throttle) return;
      lastUpdate.current = now;
    }

    callback(delta);
  });
}

// Usage
function ThrottledAnimation() {
  const meshRef = useRef<Mesh>(null);

  useConditionalFrame(
    (delta) => {
      if (meshRef.current) {
        meshRef.current.rotation.y += delta;
      }
    },
    () => meshRef.current !== null,
    0.1 // Update every 100ms instead of every frame
  );

  return (
    <mesh ref={meshRef}>
      <boxGeometry />
      <meshStandardMaterial />
    </mesh>
  );
}
```

### 7. Frustum Culling

```typescript
// components/FrustumCulled.tsx
import { useFrame, useThree } from '@react-three/fiber';
import { useRef, useState } from 'react';
import { Mesh, Box3, Frustum, Matrix4 } from 'three';

interface FrustumCulledProps {
  children: JSX.Element;
  position: [number, number, number];
}

export function FrustumCulled({ children, position }: FrustumCulledProps) {
  const { camera } = useThree();
  const meshRef = useRef<Mesh>(null);
  const [visible, setVisible] = useState(true);

  useFrame(() => {
    if (!meshRef.current) return;

    const frustum = new Frustum();
    frustum.setFromProjectionMatrix(
      new Matrix4().multiplyMatrices(
        camera.projectionMatrix,
        camera.matrixWorldInverse
      )
    );

    meshRef.current.geometry.computeBoundingBox();
    const box = new Box3().setFromObject(meshRef.current);

    setVisible(frustum.intersectsBox(box));
  });

  return visible ? (
    <group ref={meshRef} position={position}>
      {children}
    </group>
  ) : null;
}
```

### 8. Performance Monitoring

```typescript
// components/PerformanceStats.tsx
import { useFrame } from '@react-three/fiber';
import { useState } from 'react';

export function PerformanceStats() {
  const [fps, setFps] = useState(60);
  const [frameTime, setFrameTime] = useState(16);

  let lastTime = performance.now();
  let frames = 0;

  useFrame(() => {
    frames++;
    const currentTime = performance.now();
    const delta = currentTime - lastTime;

    if (delta >= 1000) {
      setFps(Math.round((frames * 1000) / delta));
      setFrameTime(delta / frames);
      frames = 0;
      lastTime = currentTime;
    }
  });

  return (
    <Html position={[0, 5, 0]}>
      <div style={{ color: 'white', background: 'rgba(0,0,0,0.8)', padding: '10px' }}>
        <div>FPS: {fps}</div>
        <div>Frame Time: {frameTime.toFixed(2)}ms</div>
        <div>Status: {fps >= 55 ? '✅ Good' : fps >= 30 ? '⚠️ OK' : '❌ Poor'}</div>
      </div>
    </Html>
  );
}
```

## Usage Examples

```typescript
// Optimized game scene
import { AdaptiveCanvas } from './components/AdaptiveCanvas';
import { InstancedObjects } from './components/InstancedObjects';
import { LODObject } from './components/LODObject';

export default function Game() {
  return (
    <AdaptiveCanvas>
      <Suspense fallback={null}>
        {/* 1000 instanced objects (single draw call) */}
        <InstancedObjects count={1000} spread={100} />

        {/* LOD objects at various distances */}
        {Array.from({ length: 10 }).map((_, i) => (
          <LODObject key={i} position={[i * 5, 0, i * 5]} />
        ))}

        {/* Heavy model with lazy loading */}
        <Model url="/models/character.glb" />
      </Suspense>

      <PerformanceStats />
    </AdaptiveCanvas>
  );
}
```

## Checklist

- [ ] Use React.memo for components
- [ ] Memoize geometries and materials
- [ ] Use InstancedMesh for 100+ objects
- [ ] Implement LOD for distant objects
- [ ] Enable AdaptiveDpr
- [ ] Use Suspense for lazy loading
- [ ] Implement frustum culling
- [ ] Monitor FPS and frame time
- [ ] Throttle expensive frame updates
- [ ] Profile with React DevTools
- [ ] Test on target mobile devices
- [ ] Set performance budget (60fps or 30fps)

## Common Pitfalls

1. **Creating objects in render**: Use useMemo
2. **Not using instancing**: Rendering objects one by one
3. **No LOD**: High poly at all distances
4. **Updating everything every frame**: Use conditionals
5. **Not profiling**: Optimizing the wrong things
6. **Tight coupling**: Hard to memoize

## Performance Tips

### React Level
- Use `React.memo` aggressively
- Memoize props with `useMemo`/`useCallback`
- Avoid inline functions in JSX
- Use context sparingly (causes many re-renders)
- Implement shouldComponentUpdate equivalent

### Three.js Level
- Use `InstancedMesh` for 100+ identical objects
- Implement LOD (2-3 detail levels)
- Merge static geometries
- Use texture atlases
- Limit material count (<50)
- Use `BufferGeometry` always
- Enable frustum culling
- Use `renderer.info` to monitor draw calls

### Mobile Specific
- Cap DPR at 1-1.5
- Use simpler materials (Lambert over Standard)
- Disable shadows on low-end
- Reduce texture sizes (512-1024px max)
- Limit particle count (<100)
- Use AdaptiveEvents
- Implement aggressive LOD
- Monitor memory usage

### Profiling
- React DevTools Profiler
- Chrome DevTools Performance tab
- Three.js renderer.info object
- FPS counter in development
- Test on real devices

## Related Skills

- `r3f-component-patterns` - Component design
- `mobile-performance` - Mobile optimization
- `threejs-performance-profiling` - Three.js specific optimization
- `r3f-state-management` - State optimization


## Skill: `r3f-state-management`
*Source: GameStudio-main*

# R3F State Management

## When to Use

Use this skill when:
- Managing global game state in R3F
- Sharing state between 3D and UI components
- Implementing player state, inventory, score
- Coordinating multiple 3D objects
- Optimizing state updates for performance

## Core Principles

1. **Zustand for Global State**: Fast, minimal re-renders
2. **React Context for Scoped State**: Component trees
3. **Local State for Component-Only**: useState
4. **Immutable Updates**: Never mutate state directly
5. **Selectors for Performance**: Subscribe to slices
6. **Avoid Props Drilling**: Use stores or context

## Implementation

### 1. Zustand Store Setup

```typescript
// stores/gameStore.ts
import { create } from 'zustand';
import { devtools, persist } from 'zustand/middleware';

interface GameState {
  // Player state
  playerPosition: [number, number, number];
  playerHealth: number;
  playerScore: number;

  // Game state
  isPaused: boolean;
  gameLevel: number;
  enemies: Array<{ id: string; position: [number, number, number] }>;

  // Actions
  setPlayerPosition: (position: [number, number, number]) => void;
  damagePlayer: (amount: number) => void;
  addScore: (points: number) => void;
  togglePause: () => void;
  nextLevel: () => void;
  spawnEnemy: (id: string, position: [number, number, number]) => void;
  removeEnemy: (id: string) => void;
  reset: () => void;
}

const initialState = {
  playerPosition: [0, 1, 0] as [number, number, number],
  playerHealth: 100,
  playerScore: 0,
  isPaused: false,
  gameLevel: 1,
  enemies: [],
};

export const useGameStore = create<GameState>()(
  devtools(
    persist(
      (set) => ({
        ...initialState,

        setPlayerPosition: (position) =>
          set({ playerPosition: position }),

        damagePlayer: (amount) =>
          set((state) => ({
            playerHealth: Math.max(0, state.playerHealth - amount),
          })),

        addScore: (points) =>
          set((state) => ({ playerScore: state.playerScore + points })),

        togglePause: () =>
          set((state) => ({ isPaused: !state.isPaused })),

        nextLevel: () =>
          set((state) => ({
            gameLevel: state.gameLevel + 1,
            enemies: [],
          })),

        spawnEnemy: (id, position) =>
          set((state) => ({
            enemies: [...state.enemies, { id, position }],
          })),

        removeEnemy: (id) =>
          set((state) => ({
            enemies: state.enemies.filter((e) => e.id !== id),
          })),

        reset: () => set(initialState),
      }),
      {
        name: 'game-storage',
        partialize: (state) => ({
          playerScore: state.playerScore,
          gameLevel: state.gameLevel,
        }),
      }
    )
  )
);
```

### 2. Using Store in Components

```typescript
// components/Player.tsx
import { useRef } from 'react';
import { useFrame } from '@react-three/fiber';
import { useGameStore } from '../stores/gameStore';
import { Mesh } from 'three';

export function Player() {
  const meshRef = useRef<Mesh>(null);

  // Subscribe to specific slice (prevents unnecessary re-renders)
  const position = useGameStore((state) => state.playerPosition);
  const health = useGameStore((state) => state.playerHealth);
  const setPosition = useGameStore((state) => state.setPlayerPosition);

  // Update store on position change
  useFrame(() => {
    if (meshRef.current) {
      const newPosition = [
        meshRef.current.position.x,
        meshRef.current.position.y,
        meshRef.current.position.z,
      ] as [number, number, number];

      // Only update if changed
      if (
        newPosition[0] !== position[0] ||
        newPosition[1] !== position[1] ||
        newPosition[2] !== position[2]
      ) {
        setPosition(newPosition);
      }
    }
  });

  // Color based on health
  const color = health > 66 ? 'green' : health > 33 ? 'yellow' : 'red';

  return (
    <mesh ref={meshRef} position={position}>
      <boxGeometry />
      <meshStandardMaterial color={color} />
    </mesh>
  );
}
```

### 3. UI Integration

```typescript
// components/HUD.tsx
import { useGameStore } from '../stores/gameStore';

export function HUD() {
  const health = useGameStore((state) => state.playerHealth);
  const score = useGameStore((state) => state.playerScore);
  const level = useGameStore((state) => state.gameLevel);
  const isPaused = useGameStore((state) => state.isPaused);
  const togglePause = useGameStore((state) => state.togglePause);

  return (
    <div className="hud">
      <div className="stat">Health: {health}%</div>
      <div className="stat">Score: {score}</div>
      <div className="stat">Level: {level}</div>

      <button onClick={togglePause}>
        {isPaused ? 'Resume' : 'Pause'}
      </button>
    </div>
  );
}
```

### 4. Derived State with Selectors

```typescript
// stores/selectors.ts
import { useGameStore } from './gameStore';
import { shallow } from 'zustand/shallow';

// Selector for player alive status
export const usePlayerAlive = () =>
  useGameStore((state) => state.playerHealth > 0);

// Selector for enemy count
export const useEnemyCount = () =>
  useGameStore((state) => state.enemies.length);

// Complex selector with shallow comparison
export const usePlayerStats = () =>
  useGameStore(
    (state) => ({
      health: state.playerHealth,
      score: state.playerScore,
      level: state.gameLevel,
    }),
    shallow
  );

// Computed value
export const useGameProgress = () =>
  useGameStore((state) => {
    const maxLevel = 10;
    return (state.gameLevel / maxLevel) * 100;
  });
```

### 5. Actions and Middleware

```typescript
// stores/actionsStore.ts
import { create } from 'zustand';

interface ActionsState {
  lastAction: string | null;
  actionHistory: string[];
  logAction: (action: string) => void;
}

export const useActionsStore = create<ActionsState>((set) => ({
  lastAction: null,
  actionHistory: [],

  logAction: (action) =>
    set((state) => ({
      lastAction: action,
      actionHistory: [...state.actionHistory.slice(-9), action],
    })),
}));

// Middleware to log all state changes
export const logger = (config: any) => (set: any, get: any, api: any) =>
  config(
    (...args: any[]) => {
      console.log('  applying', args);
      set(...args);
      console.log('  new state', get());
    },
    get,
    api
  );
```

### 6. React Context for Scoped State

```typescript
// contexts/LevelContext.tsx
import { createContext, useContext, useState, ReactNode } from 'react';

interface LevelContextValue {
  levelData: {
    enemies: number;
    timeLimit: number;
    difficulty: 'easy' | 'normal' | 'hard';
  };
  setLevelData: (data: Partial<LevelContextValue['levelData']>) => void;
}

const LevelContext = createContext<LevelContextValue | null>(null);

export function LevelProvider({ children }: { children: ReactNode }) {
  const [levelData, setLevelDataState] = useState({
    enemies: 5,
    timeLimit: 60,
    difficulty: 'normal' as const,
  });

  const setLevelData = (data: Partial<typeof levelData>) => {
    setLevelDataState((prev) => ({ ...prev, ...data }));
  };

  return (
    <LevelContext.Provider value={{ levelData, setLevelData }}>
      {children}
    </LevelContext.Provider>
  );
}

export function useLevel() {
  const context = useContext(LevelContext);
  if (!context) {
    throw new Error('useLevel must be used within LevelProvider');
  }
  return context;
}
```

### 7. Combining Stores

```typescript
// stores/index.ts
import { useGameStore } from './gameStore';
import { useActionsStore } from './actionsStore';

// Combined actions
export const useGameActions = () => {
  const gameActions = useGameStore((state) => ({
    setPlayerPosition: state.setPlayerPosition,
    damagePlayer: state.damagePlayer,
    addScore: state.addScore,
  }));

  const logAction = useActionsStore((state) => state.logAction);

  return {
    ...gameActions,
    damagePlayerWithLog: (amount: number) => {
      gameActions.damagePlayer(amount);
      logAction(`Player damaged: ${amount}`);
    },
    addScoreWithLog: (points: number) => {
      gameActions.addScore(points);
      logAction(`Score added: ${points}`);
    },
  };
};
```

### 8. Async Actions

```typescript
// stores/asyncStore.ts
import { create } from 'zustand';

interface AsyncState {
  isLoading: boolean;
  error: string | null;
  data: any | null;

  fetchData: (url: string) => Promise<void>;
  reset: () => void;
}

export const useAsyncStore = create<AsyncState>((set) => ({
  isLoading: false,
  error: null,
  data: null,

  fetchData: async (url) => {
    set({ isLoading: true, error: null });

    try {
      const response = await fetch(url);
      const data = await response.json();
      set({ data, isLoading: false });
    } catch (error) {
      set({
        error: (error as Error).message,
        isLoading: false,
      });
    }
  },

  reset: () => set({ isLoading: false, error: null, data: null }),
}));
```

### 9. Transient Updates (No Re-render)

```typescript
// stores/transientStore.ts
import { create } from 'zustand';
import { subscribeWithSelector } from 'zustand/middleware';

interface TransientState {
  mousePosition: { x: number; y: number };
  setMousePosition: (x: number, y: number) => void;
}

export const useTransientStore = create<TransientState>()(
  subscribeWithSelector((set) => ({
    mousePosition: { x: 0, y: 0 },
    setMousePosition: (x, y) => set({ mousePosition: { x, y } }),
  }))
);

// Subscribe without causing re-renders
export function subscribeToMouse(callback: (pos: { x: number; y: number }) => void) {
  return useTransientStore.subscribe(
    (state) => state.mousePosition,
    callback
  );
}

// Usage in component
function Component() {
  useEffect(() => {
    const unsubscribe = subscribeToMouse((pos) => {
      // Update Three.js object directly, no React re-render
      if (meshRef.current) {
        meshRef.current.position.x = pos.x;
        meshRef.current.position.y = pos.y;
      }
    });

    return unsubscribe;
  }, []);
}
```

## Usage Examples

```typescript
// App.tsx
import { Canvas } from '@react-three/fiber';
import { useGameStore } from './stores/gameStore';
import { Player } from './components/Player';
import { Enemy } from './components/Enemy';
import { HUD } from './components/HUD';

export default function Game() {
  const enemies = useGameStore((state) => state.enemies);
  const isPaused = useGameStore((state) => state.isPaused);

  return (
    <>
      <Canvas>
        <Player />

        {enemies.map((enemy) => (
          <Enemy key={enemy.id} id={enemy.id} position={enemy.position} />
        ))}

        {/* Pause overlay */}
        {isPaused && <PauseScreen />}
      </Canvas>

      <HUD />
    </>
  );
}
```

## Checklist

- [ ] Install Zustand (`npm install zustand`)
- [ ] Create global store for game state
- [ ] Use selectors to subscribe to slices
- [ ] Implement actions for state updates
- [ ] Connect UI components to store
- [ ] Connect 3D components to store
- [ ] Add persist middleware for save/load
- [ ] Use shallow comparison for object selectors
- [ ] Implement derived state with selectors
- [ ] Add devtools for debugging
- [ ] Test state updates don't cause unnecessary re-renders
- [ ] Profile with React DevTools

## Common Pitfalls

1. **Subscribing to entire store**: Causes many re-renders
2. **Not using selectors**: Performance issues
3. **Mutating state**: Use immutable updates
4. **Too many stores**: One or two is usually enough
5. **Storing Three.js objects**: Store data, not refs
6. **Not using shallow**: Object selectors always re-render

## Performance Tips

- Use selectors to subscribe to specific slices
- Use `shallow` for object selectors
- Batch updates in actions
- Use transient updates for high-frequency data (mouse, etc.)
- Don't store Three.js objects in state (use refs)
- Use `subscribeWithSelector` for fine-grained subscriptions
- Avoid nested objects (flatten state)
- Use immer middleware for complex updates

## Related Skills

- `r3f-component-patterns` - Component design
- `r3f-performance` - Performance optimization
- `r3f-ecs-integration` - ECS state management
- `ecs-component-patterns` - ECS components


## Skill: `threejs-animation`
*Source: GameStudio-main*

# Three.js Animation

## Quick Start

```javascript
import * as THREE from "three";

// Simple procedural animation
const clock = new THREE.Clock();

function animate() {
  const delta = clock.getDelta();
  const elapsed = clock.getElapsedTime();

  mesh.rotation.y += delta;
  mesh.position.y = Math.sin(elapsed) * 0.5;

  requestAnimationFrame(animate);
  renderer.render(scene, camera);
}
animate();
```

## Animation System Overview

Three.js animation system has three main components:

1. **AnimationClip** - Container for keyframe data
2. **AnimationMixer** - Plays animations on a root object
3. **AnimationAction** - Controls playback of a clip

## AnimationClip

Stores keyframe animation data.

```javascript
// Create animation clip
const times = [0, 1, 2]; // Keyframe times (seconds)
const values = [0, 1, 0]; // Values at each keyframe

const track = new THREE.NumberKeyframeTrack(
  ".position[y]", // Property path
  times,
  values,
);

const clip = new THREE.AnimationClip("bounce", 2, [track]);
```

### KeyframeTrack Types

```javascript
// Number track (single value)
new THREE.NumberKeyframeTrack(".opacity", times, [1, 0]);
new THREE.NumberKeyframeTrack(".material.opacity", times, [1, 0]);

// Vector track (position, scale)
new THREE.VectorKeyframeTrack(".position", times, [
  0,
  0,
  0, // t=0
  1,
  2,
  0, // t=1
  0,
  0,
  0, // t=2
]);

// Quaternion track (rotation)
const q1 = new THREE.Quaternion().setFromEuler(new THREE.Euler(0, 0, 0));
const q2 = new THREE.Quaternion().setFromEuler(new THREE.Euler(0, Math.PI, 0));
new THREE.QuaternionKeyframeTrack(
  ".quaternion",
  [0, 1],
  [q1.x, q1.y, q1.z, q1.w, q2.x, q2.y, q2.z, q2.w],
);

// Color track
new THREE.ColorKeyframeTrack(".material.color", times, [
  1,
  0,
  0, // red
  0,
  1,
  0, // green
  0,
  0,
  1, // blue
]);

// Boolean track
new THREE.BooleanKeyframeTrack(".visible", [0, 0.5, 1], [true, false, true]);

// String track (for morph targets)
new THREE.StringKeyframeTrack(
  ".morphTargetInfluences[smile]",
  [0, 1],
  ["0", "1"],
);
```

### Interpolation Modes

```javascript
const track = new THREE.VectorKeyframeTrack(".position", times, values);

// Interpolation
track.setInterpolation(THREE.InterpolateLinear); // Default
track.setInterpolation(THREE.InterpolateSmooth); // Cubic spline
track.setInterpolation(THREE.InterpolateDiscrete); // Step function
```

## AnimationMixer

Plays animations on an object and its descendants.

```javascript
const mixer = new THREE.AnimationMixer(model);

// Create action from clip
const action = mixer.clipAction(clip);
action.play();

// Update in animation loop
function animate() {
  const delta = clock.getDelta();
  mixer.update(delta); // Required!

  requestAnimationFrame(animate);
  renderer.render(scene, camera);
}
```

### Mixer Events

```javascript
mixer.addEventListener("finished", (e) => {
  console.log("Animation finished:", e.action.getClip().name);
});

mixer.addEventListener("loop", (e) => {
  console.log("Animation looped:", e.action.getClip().name);
});
```

## AnimationAction

Controls playback of an animation clip.

```javascript
const action = mixer.clipAction(clip);

// Playback control
action.play();
action.stop();
action.reset();
action.halt(fadeOutDuration);

// Playback state
action.isRunning();
action.isScheduled();

// Time control
action.time = 0.5; // Current time
action.timeScale = 1; // Playback speed (negative = reverse)
action.paused = false;

// Weight (for blending)
action.weight = 1; // 0-1, contribution to final pose
action.setEffectiveWeight(1);

// Loop modes
action.loop = THREE.LoopRepeat; // Default: loop forever
action.loop = THREE.LoopOnce; // Play once and stop
action.loop = THREE.LoopPingPong; // Alternate forward/backward
action.repetitions = 3; // Number of loops (Infinity default)

// Clamping
action.clampWhenFinished = true; // Hold last frame when done

// Blending
action.blendMode = THREE.NormalAnimationBlendMode;
action.blendMode = THREE.AdditiveAnimationBlendMode;
```

### Fade In/Out

```javascript
// Fade in
action.reset().fadeIn(0.5).play();

// Fade out
action.fadeOut(0.5);

// Crossfade between animations
const action1 = mixer.clipAction(clip1);
const action2 = mixer.clipAction(clip2);

action1.play();

// Later, crossfade to action2
action1.crossFadeTo(action2, 0.5, true);
action2.play();
```

## Loading GLTF Animations

Most common source of skeletal animations.

```javascript
import { GLTFLoader } from "three/examples/jsm/loaders/GLTFLoader.js";

const loader = new GLTFLoader();
loader.load("model.glb", (gltf) => {
  const model = gltf.scene;
  scene.add(model);

  // Create mixer
  const mixer = new THREE.AnimationMixer(model);

  // Get all clips
  const clips = gltf.animations;
  console.log(
    "Available animations:",
    clips.map((c) => c.name),
  );

  // Play first animation
  if (clips.length > 0) {
    const action = mixer.clipAction(clips[0]);
    action.play();
  }

  // Play specific animation by name
  const walkClip = THREE.AnimationClip.findByName(clips, "Walk");
  if (walkClip) {
    mixer.clipAction(walkClip).play();
  }

  // Store mixer for update loop
  window.mixer = mixer;
});

// Animation loop
function animate() {
  const delta = clock.getDelta();
  if (window.mixer) window.mixer.update(delta);

  requestAnimationFrame(animate);
  renderer.render(scene, camera);
}
```

## Skeletal Animation

### Skeleton and Bones

```javascript
// Access skeleton from skinned mesh
const skinnedMesh = model.getObjectByProperty("type", "SkinnedMesh");
const skeleton = skinnedMesh.skeleton;

// Access bones
skeleton.bones.forEach((bone) => {
  console.log(bone.name, bone.position, bone.rotation);
});

// Find specific bone by name
const headBone = skeleton.bones.find((b) => b.name === "Head");
if (headBone) headBone.rotation.y = Math.PI / 4; // Turn head

// Skeleton helper
const helper = new THREE.SkeletonHelper(model);
scene.add(helper);
```

### Programmatic Bone Animation

```javascript
function animate() {
  const time = clock.getElapsedTime();

  // Animate bone
  const headBone = skeleton.bones.find((b) => b.name === "Head");
  if (headBone) {
    headBone.rotation.y = Math.sin(time) * 0.3;
  }

  // Update mixer if also playing clips
  mixer.update(clock.getDelta());
}
```

### Bone Attachments

```javascript
// Attach object to bone
const weapon = new THREE.Mesh(weaponGeometry, weaponMaterial);
const handBone = skeleton.bones.find((b) => b.name === "RightHand");
if (handBone) handBone.add(weapon);

// Offset attachment
weapon.position.set(0, 0, 0.5);
weapon.rotation.set(0, Math.PI / 2, 0);
```

## Morph Targets

Blend between different mesh shapes.

```javascript
// Morph targets are stored in geometry
const geometry = mesh.geometry;
console.log("Morph attributes:", Object.keys(geometry.morphAttributes));

// Access morph target influences
mesh.morphTargetInfluences; // Array of weights
mesh.morphTargetDictionary; // Name -> index mapping

// Set morph target by index
mesh.morphTargetInfluences[0] = 0.5;

// Set by name
const smileIndex = mesh.morphTargetDictionary["smile"];
mesh.morphTargetInfluences[smileIndex] = 1;
```

### Animating Morph Targets

```javascript
// Procedural
function animate() {
  const t = clock.getElapsedTime();
  mesh.morphTargetInfluences[0] = (Math.sin(t) + 1) / 2;
}

// With keyframe animation
const track = new THREE.NumberKeyframeTrack(
  ".morphTargetInfluences[smile]",
  [0, 0.5, 1],
  [0, 1, 0],
);
const clip = new THREE.AnimationClip("smile", 1, [track]);
mixer.clipAction(clip).play();
```

## Animation Blending

Mix multiple animations together.

```javascript
// Setup actions
const idleAction = mixer.clipAction(idleClip);
const walkAction = mixer.clipAction(walkClip);
const runAction = mixer.clipAction(runClip);

// Play all with different weights
idleAction.play();
walkAction.play();
runAction.play();

// Set initial weights
idleAction.setEffectiveWeight(1);
walkAction.setEffectiveWeight(0);
runAction.setEffectiveWeight(0);

// Blend based on speed
function updateAnimations(speed) {
  if (speed < 0.1) {
    idleAction.setEffectiveWeight(1);
    walkAction.setEffectiveWeight(0);
    runAction.setEffectiveWeight(0);
  } else if (speed < 5) {
    const t = speed / 5;
    idleAction.setEffectiveWeight(1 - t);
    walkAction.setEffectiveWeight(t);
    runAction.setEffectiveWeight(0);
  } else {
    const t = Math.min((speed - 5) / 5, 1);
    idleAction.setEffectiveWeight(0);
    walkAction.setEffectiveWeight(1 - t);
    runAction.setEffectiveWeight(t);
  }
}
```

### Additive Blending

```javascript
// Base pose
const baseAction = mixer.clipAction(baseClip);
baseAction.play();

// Additive layer (e.g., breathing)
const additiveAction = mixer.clipAction(additiveClip);
additiveAction.blendMode = THREE.AdditiveAnimationBlendMode;
additiveAction.play();

// Convert clip to additive
THREE.AnimationUtils.makeClipAdditive(additiveClip);
```

## Animation Utilities

```javascript
import * as THREE from "three";

// Find clip by name
const clip = THREE.AnimationClip.findByName(clips, "Walk");

// Create subclip
const subclip = THREE.AnimationUtils.subclip(clip, "subclip", 0, 30, 30);

// Convert to additive
THREE.AnimationUtils.makeClipAdditive(clip);
THREE.AnimationUtils.makeClipAdditive(clip, 0, referenceClip);

// Clone clip
const clone = clip.clone();

// Get clip duration
clip.duration;

// Optimize clip (remove redundant keyframes)
clip.optimize();

// Reset clip to first frame
clip.resetDuration();
```

## Procedural Animation Patterns

### Smooth Damping

```javascript
// Smooth follow/lerp
const target = new THREE.Vector3();
const current = new THREE.Vector3();
const velocity = new THREE.Vector3();

function smoothDamp(current, target, velocity, smoothTime, deltaTime) {
  const omega = 2 / smoothTime;
  const x = omega * deltaTime;
  const exp = 1 / (1 + x + 0.48 * x * x + 0.235 * x * x * x);
  const change = current.clone().sub(target);
  const temp = velocity
    .clone()
    .add(change.clone().multiplyScalar(omega))
    .multiplyScalar(deltaTime);
  velocity.sub(temp.clone().multiplyScalar(omega)).multiplyScalar(exp);
  return target.clone().add(change.add(temp).multiplyScalar(exp));
}

function animate() {
  current.copy(smoothDamp(current, target, velocity, 0.3, delta));
  mesh.position.copy(current);
}
```

### Spring Physics

```javascript
class Spring {
  constructor(stiffness = 100, damping = 10) {
    this.stiffness = stiffness;
    this.damping = damping;
    this.position = 0;
    this.velocity = 0;
    this.target = 0;
  }

  update(dt) {
    const force = -this.stiffness * (this.position - this.target);
    const dampingForce = -this.damping * this.velocity;
    this.velocity += (force + dampingForce) * dt;
    this.position += this.velocity * dt;
    return this.position;
  }
}

const spring = new Spring(100, 10);
spring.target = 1;

function animate() {
  mesh.position.y = spring.update(delta);
}
```

### Oscillation

```javascript
function animate() {
  const t = clock.getElapsedTime();

  // Sine wave
  mesh.position.y = Math.sin(t * 2) * 0.5;

  // Bouncing
  mesh.position.y = Math.abs(Math.sin(t * 3)) * 2;

  // Circular motion
  mesh.position.x = Math.cos(t) * 2;
  mesh.position.z = Math.sin(t) * 2;

  // Figure 8
  mesh.position.x = Math.sin(t) * 2;
  mesh.position.z = Math.sin(t * 2) * 1;
}
```

## Performance Tips

1. **Share clips**: Same AnimationClip can be used on multiple mixers
2. **Optimize clips**: Call `clip.optimize()` to remove redundant keyframes
3. **Disable when off-screen**: Stop mixer updates for invisible objects
4. **Use LOD for animations**: Simpler rigs for distant characters
5. **Limit active mixers**: Each mixer.update() has a cost

```javascript
// Pause animation when not visible
mesh.onBeforeRender = () => {
  action.paused = false;
};

mesh.onAfterRender = () => {
  // Check if will be visible next frame
  if (!isInFrustum(mesh)) {
    action.paused = true;
  }
};

// Cache clips
const clipCache = new Map();
function getClip(name) {
  if (!clipCache.has(name)) {
    clipCache.set(name, loadClip(name));
  }
  return clipCache.get(name);
}
```

## See Also

- `threejs-loaders` - Loading animated GLTF models
- `threejs-scene-setup` - Clock and animation loop
- `threejs-shaders` - Vertex animation in shaders


## Skill: `threejs-animation-systems`
*Source: GameStudio-main*

# Three.js Animation Systems

## When to Use

Use this skill when:
- Animating 3D models and characters
- Implementing character locomotion
- Playing animation clips from GLTF/FBX
- Blending between animations
- Creating animation state machines

## Core Principles

1. **AnimationMixer**: Central controller for all animations
2. **AnimationClips**: Reusable animation data
3. **AnimationActions**: Runtime instances of clips
4. **Weight Blending**: Smooth transitions between animations
5. **Time Control**: Speed, loops, clamping
6. **Performance**: Update only active animations

## Implementation

### 1. Animation Manager

```typescript
import * as THREE from 'three';

export class AnimationManager {
  private mixers = new Map<THREE.Object3D, THREE.AnimationMixer>();
  private actions = new Map<string, THREE.AnimationAction>();
  private currentAction: THREE.AnimationAction | null = null;

  /**
   * Create mixer for model
   */
  createMixer(model: THREE.Object3D): THREE.AnimationMixer {
    if (this.mixers.has(model)) {
      return this.mixers.get(model)!;
    }

    const mixer = new THREE.AnimationMixer(model);
    this.mixers.set(model, mixer);
    return mixer;
  }

  /**
   * Add animation clip
   */
  addClip(
    model: THREE.Object3D,
    clip: THREE.AnimationClip,
    name: string
  ): THREE.AnimationAction {
    const mixer = this.createMixer(model);
    const action = mixer.clipAction(clip);
    this.actions.set(name, action);
    return action;
  }

  /**
   * Play animation
   */
  play(
    name: string,
    options?: {
      loop?: THREE.AnimationActionLoopStyles;
      repetitions?: number;
      clampWhenFinished?: boolean;
      fadeIn?: number;
    }
  ): THREE.AnimationAction | null {
    const action = this.actions.get(name);
    if (!action) return null;

    // Configure action
    if (options?.loop !== undefined) {
      action.setLoop(options.loop, options.repetitions ?? Infinity);
    }

    if (options?.clampWhenFinished) {
      action.clampWhenFinished = true;
    }

    // Fade in
    if (options?.fadeIn && options.fadeIn > 0) {
      action.reset();
      action.fadeIn(options.fadeIn);
    }

    action.play();
    this.currentAction = action;

    return action;
  }

  /**
   * Cross-fade between animations
   */
  crossFade(
    fromName: string,
    toName: string,
    duration: number = 0.3
  ): THREE.AnimationAction | null {
    const fromAction = this.actions.get(fromName);
    const toAction = this.actions.get(toName);

    if (!fromAction || !toAction) return null;

    // Start new action
    toAction.reset();
    toAction.setEffectiveTimeScale(1);
    toAction.setEffectiveWeight(1);
    toAction.play();

    // Cross-fade
    fromAction.crossFadeTo(toAction, duration, true);

    this.currentAction = toAction;
    return toAction;
  }

  /**
   * Stop animation
   */
  stop(name: string, fadeOut: number = 0): void {
    const action = this.actions.get(name);
    if (!action) return;

    if (fadeOut > 0) {
      action.fadeOut(fadeOut);
      setTimeout(() => action.stop(), fadeOut * 1000);
    } else {
      action.stop();
    }
  }

  /**
   * Update all mixers
   */
  update(deltaTime: number): void {
    this.mixers.forEach(mixer => mixer.update(deltaTime));
  }

  /**
   * Get action by name
   */
  getAction(name: string): THREE.AnimationAction | undefined {
    return this.actions.get(name);
  }

  /**
   * Dispose all animations
   */
  dispose(): void {
    this.actions.forEach(action => action.stop());
    this.mixers.forEach(mixer => mixer.uncacheRoot(mixer.getRoot()));
    this.mixers.clear();
    this.actions.clear();
  }
}
```

### 2. Animation State Machine

```typescript
export type AnimationState = 'idle' | 'walk' | 'run' | 'jump' | 'attack';

export interface StateTransition {
  from: AnimationState;
  to: AnimationState;
  duration: number;
}

export class AnimationStateMachine {
  private currentState: AnimationState = 'idle';
  private animationManager: AnimationManager;
  private transitions: StateTransition[] = [];

  constructor(animationManager: AnimationManager) {
    this.animationManager = animationManager;
  }

  /**
   * Add state transition
   */
  addTransition(from: AnimationState, to: AnimationState, duration: number = 0.3): void {
    this.transitions.push({ from, to, duration });
  }

  /**
   * Change state with transition
   */
  setState(newState: AnimationState): void {
    if (newState === this.currentState) return;

    const transition = this.transitions.find(
      t => t.from === this.currentState && t.to === newState
    );

    const duration = transition?.duration ?? 0.3;

    this.animationManager.crossFade(this.currentState, newState, duration);
    this.currentState = newState;
  }

  getCurrentState(): AnimationState {
    return this.currentState;
  }
}
```

### 3. Character Animation Controller

```typescript
export class CharacterAnimationController {
  private animationManager: AnimationManager;
  private stateMachine: AnimationStateMachine;
  private isMoving = false;
  private isRunning = false;
  private isJumping = false;

  constructor(model: THREE.Object3D, clips: THREE.AnimationClip[]) {
    this.animationManager = new AnimationManager();

    // Add all clips
    clips.forEach(clip => {
      this.animationManager.addClip(model, clip, clip.name);
    });

    // Set up state machine
    this.stateMachine = new AnimationStateMachine(this.animationManager);

    // Define transitions
    this.stateMachine.addTransition('idle', 'walk', 0.2);
    this.stateMachine.addTransition('walk', 'idle', 0.2);
    this.stateMachine.addTransition('walk', 'run', 0.3);
    this.stateMachine.addTransition('run', 'walk', 0.3);
    this.stateMachine.addTransition('idle', 'jump', 0.1);
    this.stateMachine.addTransition('walk', 'jump', 0.1);
    this.stateMachine.addTransition('run', 'jump', 0.1);
    this.stateMachine.addTransition('jump', 'idle', 0.2);

    // Start with idle
    this.animationManager.play('idle', {
      loop: THREE.LoopRepeat,
    });
  }

  /**
   * Set movement state
   */
  setMovement(velocity: number): void {
    const wasMoving = this.isMoving;
    const wasRunning = this.isRunning;

    this.isMoving = Math.abs(velocity) > 0.1;
    this.isRunning = Math.abs(velocity) > 5;

    if (!this.isJumping) {
      if (this.isRunning && !wasRunning) {
        this.stateMachine.setState('run');
      } else if (this.isMoving && !this.isRunning && wasRunning) {
        this.stateMachine.setState('walk');
      } else if (this.isMoving && !wasMoving) {
        this.stateMachine.setState('walk');
      } else if (!this.isMoving && wasMoving) {
        this.stateMachine.setState('idle');
      }
    }
  }

  /**
   * Trigger jump
   */
  jump(): void {
    if (this.isJumping) return;

    this.isJumping = true;
    this.stateMachine.setState('jump');

    // Get jump animation duration
    const jumpAction = this.animationManager.getAction('jump');
    if (jumpAction) {
      const duration = jumpAction.getClip().duration;

      setTimeout(() => {
        this.isJumping = false;
        this.stateMachine.setState(this.isMoving ? 'walk' : 'idle');
      }, duration * 1000);
    }
  }

  /**
   * Trigger attack
   */
  attack(): void {
    const currentState = this.stateMachine.getCurrentState();

    // Play attack animation
    this.animationManager.play('attack', {
      loop: THREE.LoopOnce,
      clampWhenFinished: true,
      fadeIn: 0.1,
    });

    // Return to previous state after attack
    const attackAction = this.animationManager.getAction('attack');
    if (attackAction) {
      const duration = attackAction.getClip().duration;

      setTimeout(() => {
        this.stateMachine.setState(currentState);
      }, duration * 1000);
    }
  }

  /**
   * Update animations
   */
  update(deltaTime: number): void {
    this.animationManager.update(deltaTime);
  }

  dispose(): void {
    this.animationManager.dispose();
  }
}
```

### 4. Animation Blending

```typescript
export class AnimationBlender {
  private mixer: THREE.AnimationMixer;
  private blendedAction?: THREE.AnimationAction;

  constructor(model: THREE.Object3D) {
    this.mixer = new THREE.AnimationMixer(model);
  }

  /**
   * Blend two animations with weight
   */
  blend(
    clip1: THREE.AnimationClip,
    clip2: THREE.AnimationClip,
    weight: number // 0 = clip1, 1 = clip2
  ): void {
    const action1 = this.mixer.clipAction(clip1);
    const action2 = this.mixer.clipAction(clip2);

    action1.setEffectiveWeight(1 - weight);
    action2.setEffectiveWeight(weight);

    action1.play();
    action2.play();
  }

  /**
   * Create additive animation
   */
  createAdditiveAnimation(
    baseClip: THREE.AnimationClip,
    additiveClip: THREE.AnimationClip,
    weight: number = 1.0
  ): void {
    const baseAction = this.mixer.clipAction(baseClip);
    const additiveAction = this.mixer.clipAction(additiveClip);

    baseAction.play();

    // Set additive blending
    additiveAction.blendMode = THREE.AdditiveAnimationBlendMode;
    additiveAction.setEffectiveWeight(weight);
    additiveAction.play();
  }

  update(deltaTime: number): void {
    this.mixer.update(deltaTime);
  }
}
```

### 5. Procedural Animation

```typescript
export class ProceduralAnimation {
  /**
   * Animate object along path
   */
  static animateAlongPath(
    object: THREE.Object3D,
    path: THREE.CurvePath<THREE.Vector3>,
    duration: number,
    onUpdate?: (t: number) => void
  ): void {
    const startTime = performance.now();

    const animate = () => {
      const elapsed = (performance.now() - startTime) / 1000;
      const t = Math.min(elapsed / duration, 1);

      const point = path.getPointAt(t);
      object.position.copy(point);

      // Look ahead for rotation
      if (t < 1) {
        const lookAt = path.getPointAt(Math.min(t + 0.01, 1));
        object.lookAt(lookAt);
      }

      onUpdate?.(t);

      if (t < 1) {
        requestAnimationFrame(animate);
      }
    };

    animate();
  }

  /**
   * Bounce animation
   */
  static bounce(
    object: THREE.Object3D,
    height: number,
    duration: number
  ): void {
    const startY = object.position.y;
    const startTime = performance.now();

    const animate = () => {
      const elapsed = (performance.now() - startTime) / 1000;
      const t = (elapsed % duration) / duration;

      // Parabolic bounce
      const bounce = Math.sin(t * Math.PI);
      object.position.y = startY + bounce * height;

      requestAnimationFrame(animate);
    };

    animate();
  }

  /**
   * Rotate continuously
   */
  static rotate(
    object: THREE.Object3D,
    axis: 'x' | 'y' | 'z',
    speed: number
  ): () => void {
    const startTime = performance.now();
    let animationId: number;

    const animate = () => {
      const elapsed = (performance.now() - startTime) / 1000;

      object.rotation[axis] = elapsed * speed;

      animationId = requestAnimationFrame(animate);
    };

    animate();

    // Return stop function
    return () => cancelAnimationFrame(animationId);
  }
}
```

## Usage Examples

```typescript
// Load model with animations
import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader';

const loader = new GLTFLoader();
loader.load('/models/character.glb', (gltf) => {
  const model = gltf.scene;
  const animations = gltf.animations;

  // Create animation controller
  const controller = new CharacterAnimationController(model, animations);

  // Update in game loop
  function animate(deltaTime: number) {
    // Update based on input
    const velocity = getPlayerVelocity();
    controller.setMovement(velocity);

    // Update animations
    controller.update(deltaTime);
  }

  // Handle input
  if (input.wasActionJustPressed('jump')) {
    controller.jump();
  }

  if (input.wasActionJustPressed('attack')) {
    controller.attack();
  }
});

// Simple animation manager
const animManager = new AnimationManager();
animManager.addClip(model, walkClip, 'walk');
animManager.addClip(model, runClip, 'run');

// Cross-fade
animManager.crossFade('walk', 'run', 0.3);

// Update
animManager.update(deltaTime);
```

## Checklist

- [ ] Create AnimationMixer for each animated model
- [ ] Load animation clips from GLTF/FBX
- [ ] Set up AnimationActions for each clip
- [ ] Implement state machine for transitions
- [ ] Configure loop modes (LoopOnce, LoopRepeat, LoopPingPong)
- [ ] Use cross-fading for smooth transitions
- [ ] Set clampWhenFinished for one-shot animations
- [ ] Update mixer every frame with delta time
- [ ] Dispose mixers when models are removed
- [ ] Test all animation transitions
- [ ] Optimize: only update active animations
- [ ] Use time scale for slow-motion effects

## Common Pitfalls

1. **Not updating mixer**: Animations don't play
2. **Wrong delta time units**: Animations too fast/slow
3. **Memory leaks**: Not disposing mixers
4. **Instant transitions**: No cross-fading looks choppy
5. **Wrong loop mode**: Animations don't repeat properly
6. **Not resetting actions**: Actions start from wrong time

## Performance Tips

- Only update active mixers (skip when paused/inactive)
- Use `AnimationAction.setEffectiveWeight(0)` to disable without stopping
- Cache AnimationActions, don't recreate each frame
- Limit number of simultaneous animations per model
- Use simpler rigs for mobile (fewer bones)
- Consider animation LOD (simpler animations at distance)
- Use `mixer.stopAllAction()` when model is far away

## Related Skills

- `threejs-model-loading` - Loading animated models
- `threejs-animation` - Keyframe, skeletal, and morph-target animation
- `ecs-component-patterns` - Animation components
- `camera-system` - Syncing camera with animations


## Skill: `threejs-best-practices`
*Source: GameStudio-main*

# Three.js Best Practices

## When to Use

Use this skill when:
- Starting a new Three.js project
- Optimizing existing Three.js applications
- Preparing for production deployment
- Debugging performance issues
- Establishing coding standards
- Training team members

## Core Principles

1. **Measure First**: Profile before optimizing
2. **Start Simple**: Add complexity gradually
3. **Dispose Everything**: Prevent memory leaks
4. **Share Resources**: Reuse geometries, materials, textures
5. **Target Devices**: Test on actual hardware
6. **Progressive Enhancement**: Core experience + enhancements

## Best Practices

### 1. Project Setup

```typescript
// ✅ Good: Organized structure
/src
  /scenes
    MainScene.ts
    LevelScene.ts
  /entities
    Player.ts
    Enemy.ts
  /systems
    RenderSystem.ts
    PhysicsSystem.ts
  /components
    Transform.ts
    Renderable.ts
  /assets
    /textures
    /models
    /shaders
  /utils
    AssetLoader.ts
    PerformanceMonitor.ts
  main.ts

// ❌ Bad: Everything in one file
main.ts (5000+ lines)
```

### 2. Resource Management

```typescript
// ✅ Good: Proper disposal
class ResourceManager {
  private resources = new Map<string, THREE.Object3D>();

  load(id: string, resource: THREE.Object3D): void {
    this.resources.set(id, resource);
  }

  dispose(): void {
    this.resources.forEach((resource) => {
      resource.traverse((child) => {
        if (child instanceof THREE.Mesh) {
          child.geometry.dispose();

          if (Array.isArray(child.material)) {
            child.material.forEach((mat) => mat.dispose());
          } else {
            child.material.dispose();
          }
        }
      });
    });

    this.resources.clear();
  }
}

// ❌ Bad: No disposal
const mesh = new THREE.Mesh(geometry, material);
scene.add(mesh);
// Later...
scene.remove(mesh); // Memory leak! Geometry and material still in memory
```

### 3. Geometry Sharing

```typescript
// ✅ Good: Share geometry
const boxGeometry = new THREE.BoxGeometry(1, 1, 1);
const material1 = new THREE.MeshStandardMaterial({ color: 0xff0000 });
const material2 = new THREE.MeshStandardMaterial({ color: 0x00ff00 });

const box1 = new THREE.Mesh(boxGeometry, material1);
const box2 = new THREE.Mesh(boxGeometry, material2); // Reuse geometry

// ❌ Bad: Create new geometry for each mesh
const box1 = new THREE.Mesh(new THREE.BoxGeometry(1, 1, 1), material1);
const box2 = new THREE.Mesh(new THREE.BoxGeometry(1, 1, 1), material2);
```

### 4. Update Loop

```typescript
// ✅ Good: Fixed timestep for physics, variable for rendering
class GameLoop {
  private lastTime = 0;
  private accumulator = 0;
  private readonly fixedDeltaTime = 1 / 60; // 60 FPS physics

  update(currentTime: number): void {
    const deltaTime = Math.min((currentTime - this.lastTime) / 1000, 0.1);
    this.lastTime = currentTime;

    this.accumulator += deltaTime;

    // Fixed timestep for physics
    while (this.accumulator >= this.fixedDeltaTime) {
      this.updatePhysics(this.fixedDeltaTime);
      this.accumulator -= this.fixedDeltaTime;
    }

    // Variable timestep for rendering
    this.render(deltaTime);
  }

  private updatePhysics(dt: number): void {
    // Physics updates with fixed timestep
  }

  private render(dt: number): void {
    // Render with variable timestep
  }
}

// ❌ Bad: Inconsistent timesteps
function animate() {
  const deltaTime = clock.getDelta(); // Varies wildly
  updatePhysics(deltaTime); // Physics becomes unstable
  renderer.render(scene, camera);
}
```

### 5. Draw Call Optimization

```typescript
// ✅ Good: Minimize draw calls
// Use InstancedMesh for repeated objects
const instancedMesh = new THREE.InstancedMesh(geometry, material, 1000);
scene.add(instancedMesh); // 1 draw call

// Merge static geometry
const mergedGeometry = BufferGeometryUtils.mergeBufferGeometries([geo1, geo2, geo3]);
const mergedMesh = new THREE.Mesh(mergedGeometry, material);
scene.add(mergedMesh); // 1 draw call instead of 3

// ❌ Bad: One mesh per object
for (let i = 0; i < 1000; i++) {
  const mesh = new THREE.Mesh(geometry, material.clone()); // 1000 draw calls!
  scene.add(mesh);
}
```

### 6. Material Management

```typescript
// ✅ Good: Share materials
const materialLibrary = {
  metal: new THREE.MeshStandardMaterial({ metalness: 1, roughness: 0.2 }),
  wood: new THREE.MeshStandardMaterial({ metalness: 0, roughness: 0.8 }),
  glass: new THREE.MeshPhysicalMaterial({ transmission: 1, thickness: 0.5 }),
};

// Reuse materials
mesh1.material = materialLibrary.metal;
mesh2.material = materialLibrary.metal;

// ❌ Bad: Create new material for each object
mesh1.material = new THREE.MeshStandardMaterial({ metalness: 1, roughness: 0.2 });
mesh2.material = new THREE.MeshStandardMaterial({ metalness: 1, roughness: 0.2 });
```

### 7. Texture Optimization

```typescript
// ✅ Good: Compressed textures, mipmaps, proper sizing
const textureLoader = new THREE.TextureLoader();

async function loadOptimizedTexture(url: string): Promise<THREE.Texture> {
  const texture = await textureLoader.loadAsync(url);

  // Enable mipmaps
  texture.generateMipmaps = true;
  texture.minFilter = THREE.LinearMipmapLinearFilter;
  texture.magFilter = THREE.LinearFilter;

  // Anisotropic filtering (improves quality at angles)
  texture.anisotropy = renderer.capabilities.getMaxAnisotropy();

  return texture;
}

// ❌ Bad: No optimization
const texture = textureLoader.load('/huge-texture-8k.png'); // Way too large!
texture.minFilter = THREE.LinearFilter; // No mipmaps = shimmering
```

### 8. Camera Management

```typescript
// ✅ Good: Configure camera properly
const camera = new THREE.PerspectiveCamera(
  75, // FOV: 60-75 for games, 45-60 for architectural
  window.innerWidth / window.innerHeight,
  0.1, // Near: As far as possible without clipping
  1000  // Far: Only as far as needed
);

// Update on resize
window.addEventListener('resize', () => {
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth, window.innerHeight);
});

// ❌ Bad: Extreme values
const camera = new THREE.PerspectiveCamera(
  120, // Too wide, distortion
  window.innerWidth / window.innerHeight,
  0.001, // Too close, z-fighting
  100000 // Too far, precision issues
);
```

### 9. Lighting Strategy

```typescript
// ✅ Good: Limited, strategic lights
const lights = {
  ambient: new THREE.AmbientLight(0x404040, 0.5),
  sun: new THREE.DirectionalLight(0xffffff, 1),
  point1: new THREE.PointLight(0xff0000, 1, 10),
  point2: new THREE.PointLight(0x00ff00, 1, 10),
};

// Only 4 lights affecting meshes
scene.add(lights.ambient, lights.sun, lights.point1, lights.point2);

// ❌ Bad: Too many lights
for (let i = 0; i < 50; i++) {
  const light = new THREE.PointLight(0xffffff, 1, 10);
  scene.add(light); // Performance disaster!
}
```

### 10. Error Handling

```typescript
// ✅ Good: Graceful error handling
class AssetLoader {
  async loadModel(url: string): Promise<THREE.Object3D> {
    try {
      const loader = new GLTFLoader();
      const gltf = await loader.loadAsync(url);
      return gltf.scene;
    } catch (error) {
      console.error(`Failed to load model: ${url}`, error);

      // Return placeholder
      const placeholder = new THREE.Mesh(
        new THREE.BoxGeometry(1, 1, 1),
        new THREE.MeshBasicMaterial({ color: 0xff00ff, wireframe: true })
      );

      return placeholder;
    }
  }
}

// ❌ Bad: No error handling
async loadModel(url: string): Promise<THREE.Object3D> {
  const loader = new GLTFLoader();
  const gltf = await loader.loadAsync(url); // Crashes on error
  return gltf.scene;
}
```

## Performance Checklist

### Development
- [ ] Use renderer.info to monitor draw calls
- [ ] Profile with Chrome DevTools
- [ ] Test on target devices (not just dev machine)
- [ ] Set performance budgets (FPS, draw calls, memory)
- [ ] Use Stats.js or similar for real-time monitoring
- [ ] Enable source maps for debugging

### Geometry
- [ ] Share geometries when possible
- [ ] Use InstancedMesh for 100+ identical objects
- [ ] Merge static geometry
- [ ] Use appropriate detail levels (don't over-triangulate)
- [ ] Implement LOD for distant objects
- [ ] Dispose unused geometries

### Materials
- [ ] Limit unique materials (<50 on mobile, <200 on desktop)
- [ ] Share materials when possible
- [ ] Use simpler materials when appropriate (Lambert vs Standard)
- [ ] Disable features you don't need (e.g., vertex colors)
- [ ] Use material.needsUpdate sparingly

### Textures
- [ ] Compress textures (KTX2, Basis)
- [ ] Use appropriate resolutions (512-2048px most cases)
- [ ] Enable mipmaps for minification
- [ ] Use texture atlases
- [ ] Dispose unused textures
- [ ] Limit total texture memory (<100MB on mobile)

### Lighting
- [ ] Limit active lights (4-8 total)
- [ ] Use hemisphere + directional instead of many point lights
- [ ] Bake static lighting when possible
- [ ] Disable shadows on distant/small lights
- [ ] Use light probes for indirect lighting

### Shadows
- [ ] Limit shadow-casting lights (1-3)
- [ ] Use appropriate shadow map sizes (512-2048)
- [ ] Configure shadow camera frustum tightly
- [ ] Disable shadows on small/distant objects
- [ ] Use PCFSoftShadowMap or lower

### Post-Processing
- [ ] Limit passes (2-3 on mobile, 4-6 on desktop)
- [ ] Use lower resolution for expensive effects
- [ ] Provide quality settings
- [ ] Skip post-processing on very low-end devices

## Production Deployment

### Before Release
```typescript
// ✅ Enable production optimizations
renderer.shadowMap.autoUpdate = false; // Update manually when needed
renderer.info.autoReset = false; // Reset manually

// Use production builds
import * as THREE from 'three/build/three.module.js'; // Tree-shaken

// Compress assets
// - Use Draco for geometry
// - Use KTX2/Basis for textures
// - Minify and gzip JavaScript

// Add loading screens
class LoadingManager {
  private manager = new THREE.LoadingManager();

  constructor() {
    this.manager.onProgress = (url, loaded, total) => {
      const progress = (loaded / total) * 100;
      console.log(`Loading: ${progress}%`);
    };

    this.manager.onLoad = () => {
      console.log('Loading complete');
    };

    this.manager.onError = (url) => {
      console.error(`Error loading: ${url}`);
    };
  }

  getManager(): THREE.LoadingManager {
    return this.manager;
  }
}
```

### Monitoring
```typescript
// Add performance monitoring
class PerformanceTracker {
  track(event: string, data: any): void {
    // Send to analytics
    if (typeof window.analytics !== 'undefined') {
      window.analytics.track(event, {
        fps: Math.round(1 / data.deltaTime),
        drawCalls: renderer.info.render.calls,
        triangles: renderer.info.render.triangles,
        ...data,
      });
    }
  }
}
```

## Common Anti-Patterns

### ❌ Creating Objects in Render Loop
```typescript
// BAD
function animate() {
  const box = new THREE.Mesh(geometry, material); // Creates every frame!
  scene.add(box);
}

// GOOD
const box = new THREE.Mesh(geometry, material); // Create once
scene.add(box);

function animate() {
  // Just update position
  box.position.x += 0.1;
}
```

### ❌ Not Using Object Pooling
```typescript
// BAD
function spawnBullet() {
  const bullet = new THREE.Mesh(geometry, material);
  scene.add(bullet);
  // Later...
  scene.remove(bullet); // Creates garbage
}

// GOOD
class BulletPool {
  private pool: THREE.Mesh[] = [];

  acquire(): THREE.Mesh {
    return this.pool.pop() || new THREE.Mesh(geometry, material);
  }

  release(bullet: THREE.Mesh): void {
    bullet.visible = false;
    this.pool.push(bullet);
  }
}
```

### ❌ Excessive clone() Usage
```typescript
// BAD
const material1 = baseMaterial.clone(); // Heavy operation
const material2 = baseMaterial.clone();
const material3 = baseMaterial.clone();

// GOOD
const material = baseMaterial; // Share when possible
// OR use variants
const redMaterial = baseMaterial.clone();
redMaterial.color.set(0xff0000);
// Reuse redMaterial for all red objects
```

## Debugging Tips

### Visual Debugging
```typescript
// Helpers
scene.add(new THREE.AxesHelper(5));
scene.add(new THREE.GridHelper(100, 100));

const light = new THREE.DirectionalLight();
scene.add(new THREE.DirectionalLightHelper(light));

const camera = new THREE.PerspectiveCamera();
scene.add(new THREE.CameraHelper(camera));

// Wireframe mode
material.wireframe = true;

// Bounding boxes
const box = new THREE.Box3().setFromObject(mesh);
const helper = new THREE.Box3Helper(box, 0xffff00);
scene.add(helper);
```

### Performance Debugging
```typescript
// Check renderer info
console.log('Draw calls:', renderer.info.render.calls);
console.log('Triangles:', renderer.info.render.triangles);
console.log('Geometries:', renderer.info.memory.geometries);
console.log('Textures:', renderer.info.memory.textures);

// Profile specific operations
console.time('updatePhysics');
updatePhysics(deltaTime);
console.timeEnd('updatePhysics');
```

## Related Skills

- All other Three.js skills in this repository
- `mobile-performance` - Mobile-specific optimization
- `ecs-architecture` - Architecture patterns
- `typescript-game-types` - Type safety

## References

- Three.js Documentation: https://threejs.org/docs/
- Three.js Examples: https://threejs.org/examples/
- Three.js Fundamentals: https://threejsfundamentals.org/
- Performance Tips: https://discoverthreejs.com/tips-and-tricks/


## Skill: `threejs-camera-controls`
*Source: GameStudio-main*

# Three.js Camera Controls

## When to Use

Use this skill when:
- Implementing camera movement and controls
- Creating orbit/pan/zoom functionality
- Building first-person or third-person views
- Implementing cinematic camera paths
- Managing multiple camera perspectives

## Core Principles

1. **Smooth Movement**: Use lerp/slerp for natural motion
2. **Constraints**: Limit camera movement to valid ranges
3. **Input Handling**: Support mouse, touch, and gamepad
4. **Performance**: Update camera efficiently
5. **Predictable Behavior**: Consistent controls across platforms
6. **Decoupled**: Separate camera logic from scene logic

## Implementation

### 1. Orbit Camera

```typescript
// cameras/OrbitCameraController.ts
import * as THREE from 'three';

export interface OrbitControlsConfig {
  target?: THREE.Vector3;
  minDistance?: number;
  maxDistance?: number;
  minPolarAngle?: number;
  maxPolarAngle?: number;
  enableDamping?: boolean;
  dampingFactor?: number;
  enableZoom?: boolean;
  enablePan?: boolean;
  enableRotate?: boolean;
}

export class OrbitCameraController {
  private camera: THREE.PerspectiveCamera;
  private domElement: HTMLElement;
  private target: THREE.Vector3;

  // Spherical coordinates
  private spherical = new THREE.Spherical();
  private sphericalDelta = new THREE.Spherical();

  // Pan
  private panOffset = new THREE.Vector3();

  // State
  private rotateStart = new THREE.Vector2();
  private rotateEnd = new THREE.Vector2();
  private rotateDelta = new THREE.Vector2();

  private panStart = new THREE.Vector2();
  private panEnd = new THREE.Vector2();
  private panDelta = new THREE.Vector2();

  private scale = 1;
  private zoomSpeed = 1.0;

  private config: Required<OrbitControlsConfig>;

  constructor(
    camera: THREE.PerspectiveCamera,
    domElement: HTMLElement,
    config: OrbitControlsConfig = {}
  ) {
    this.camera = camera;
    this.domElement = domElement;
    this.target = config.target || new THREE.Vector3();

    this.config = {
      target: this.target,
      minDistance: config.minDistance ?? 1,
      maxDistance: config.maxDistance ?? Infinity,
      minPolarAngle: config.minPolarAngle ?? 0,
      maxPolarAngle: config.maxPolarAngle ?? Math.PI,
      enableDamping: config.enableDamping ?? true,
      dampingFactor: config.dampingFactor ?? 0.05,
      enableZoom: config.enableZoom ?? true,
      enablePan: config.enablePan ?? true,
      enableRotate: config.enableRotate ?? true,
    };

    this.setupEventListeners();
    this.update();
  }

  private setupEventListeners(): void {
    this.domElement.addEventListener('contextmenu', this.onContextMenu);
    this.domElement.addEventListener('pointerdown', this.onPointerDown);
    this.domElement.addEventListener('wheel', this.onMouseWheel);
    this.domElement.addEventListener('touchstart', this.onTouchStart);
  }

  private onContextMenu = (event: Event): void => {
    event.preventDefault();
  };

  private onPointerDown = (event: PointerEvent): void => {
    if (event.button === 0 && this.config.enableRotate) {
      this.rotateStart.set(event.clientX, event.clientY);
      this.domElement.addEventListener('pointermove', this.onPointerMove);
      this.domElement.addEventListener('pointerup', this.onPointerUp);
    } else if (event.button === 2 && this.config.enablePan) {
      this.panStart.set(event.clientX, event.clientY);
      this.domElement.addEventListener('pointermove', this.onPointerMovePan);
      this.domElement.addEventListener('pointerup', this.onPointerUp);
    }
  };

  private onPointerMove = (event: PointerEvent): void => {
    this.rotateEnd.set(event.clientX, event.clientY);
    this.rotateDelta.subVectors(this.rotateEnd, this.rotateStart).multiplyScalar(0.01);

    this.sphericalDelta.theta -= this.rotateDelta.x;
    this.sphericalDelta.phi -= this.rotateDelta.y;

    this.rotateStart.copy(this.rotateEnd);
  };

  private onPointerMovePan = (event: PointerEvent): void => {
    this.panEnd.set(event.clientX, event.clientY);
    this.panDelta.subVectors(this.panEnd, this.panStart).multiplyScalar(0.01);

    this.pan(this.panDelta.x, this.panDelta.y);

    this.panStart.copy(this.panEnd);
  };

  private onPointerUp = (): void => {
    this.domElement.removeEventListener('pointermove', this.onPointerMove);
    this.domElement.removeEventListener('pointermove', this.onPointerMovePan);
    this.domElement.removeEventListener('pointerup', this.onPointerUp);
  };

  private onMouseWheel = (event: WheelEvent): void => {
    if (!this.config.enableZoom) return;

    event.preventDefault();

    if (event.deltaY < 0) {
      this.scale /= 0.95;
    } else {
      this.scale *= 0.95;
    }
  };

  private onTouchStart = (event: TouchEvent): void => {
    if (event.touches.length === 1 && this.config.enableRotate) {
      this.rotateStart.set(event.touches[0].clientX, event.touches[0].clientY);
    }
  };

  private pan(deltaX: number, deltaY: number): void {
    const offset = new THREE.Vector3();
    const targetDistance = this.camera.position.distanceTo(this.target);

    // X axis
    offset.copy(this.camera.up).multiplyScalar(deltaY * targetDistance);
    this.panOffset.add(offset);

    // Y axis
    offset.setFromMatrixColumn(this.camera.matrix, 0);
    offset.multiplyScalar(-deltaX * targetDistance);
    this.panOffset.add(offset);
  }

  update(): void {
    const offset = new THREE.Vector3();
    const quat = new THREE.Quaternion().setFromUnitVectors(
      this.camera.up,
      new THREE.Vector3(0, 1, 0)
    );
    const quatInverse = quat.clone().invert();

    offset.copy(this.camera.position).sub(this.target);
    offset.applyQuaternion(quat);

    this.spherical.setFromVector3(offset);

    if (this.config.enableDamping) {
      this.spherical.theta += this.sphericalDelta.theta * this.config.dampingFactor;
      this.spherical.phi += this.sphericalDelta.phi * this.config.dampingFactor;
    } else {
      this.spherical.theta += this.sphericalDelta.theta;
      this.spherical.phi += this.sphericalDelta.phi;
    }

    // Clamp
    this.spherical.phi = Math.max(
      this.config.minPolarAngle,
      Math.min(this.config.maxPolarAngle, this.spherical.phi)
    );

    this.spherical.radius *= this.scale;
    this.spherical.radius = Math.max(
      this.config.minDistance,
      Math.min(this.config.maxDistance, this.spherical.radius)
    );

    // Apply pan
    this.target.add(this.panOffset);

    offset.setFromSpherical(this.spherical);
    offset.applyQuaternion(quatInverse);

    this.camera.position.copy(this.target).add(offset);
    this.camera.lookAt(this.target);

    if (this.config.enableDamping) {
      this.sphericalDelta.theta *= 1 - this.config.dampingFactor;
      this.sphericalDelta.phi *= 1 - this.config.dampingFactor;
      this.panOffset.multiplyScalar(1 - this.config.dampingFactor);
    } else {
      this.sphericalDelta.set(0, 0, 0);
      this.panOffset.set(0, 0, 0);
    }

    this.scale = 1;
  }

  dispose(): void {
    this.domElement.removeEventListener('contextmenu', this.onContextMenu);
    this.domElement.removeEventListener('pointerdown', this.onPointerDown);
    this.domElement.removeEventListener('wheel', this.onMouseWheel);
    this.domElement.removeEventListener('touchstart', this.onTouchStart);
  }
}
```

### 2. First-Person Camera

```typescript
// cameras/FirstPersonCamera.ts
import * as THREE from 'three';

export class FirstPersonCamera {
  private camera: THREE.PerspectiveCamera;
  private velocity = new THREE.Vector3();
  private direction = new THREE.Vector3();

  private moveForward = false;
  private moveBackward = false;
  private moveLeft = false;
  private moveRight = false;

  private yaw = 0;
  private pitch = 0;

  private speed = 10;
  private mouseSensitivity = 0.002;

  constructor(camera: THREE.PerspectiveCamera, domElement: HTMLElement) {
    this.camera = camera;

    this.setupControls(domElement);
  }

  private setupControls(domElement: HTMLElement): void {
    domElement.addEventListener('click', () => {
      domElement.requestPointerLock();
    });

    document.addEventListener('pointerlockchange', () => {
      if (document.pointerLockElement === domElement) {
        document.addEventListener('mousemove', this.onMouseMove);
      } else {
        document.removeEventListener('mousemove', this.onMouseMove);
      }
    });

    document.addEventListener('keydown', this.onKeyDown);
    document.addEventListener('keyup', this.onKeyUp);
  }

  private onMouseMove = (event: MouseEvent): void => {
    this.yaw -= event.movementX * this.mouseSensitivity;
    this.pitch -= event.movementY * this.mouseSensitivity;

    // Clamp pitch
    this.pitch = Math.max(-Math.PI / 2, Math.min(Math.PI / 2, this.pitch));
  };

  private onKeyDown = (event: KeyboardEvent): void => {
    switch (event.code) {
      case 'KeyW':
      case 'ArrowUp':
        this.moveForward = true;
        break;
      case 'KeyS':
      case 'ArrowDown':
        this.moveBackward = true;
        break;
      case 'KeyA':
      case 'ArrowLeft':
        this.moveLeft = true;
        break;
      case 'KeyD':
      case 'ArrowRight':
        this.moveRight = true;
        break;
    }
  };

  private onKeyUp = (event: KeyboardEvent): void => {
    switch (event.code) {
      case 'KeyW':
      case 'ArrowUp':
        this.moveForward = false;
        break;
      case 'KeyS':
      case 'ArrowDown':
        this.moveBackward = false;
        break;
      case 'KeyA':
      case 'ArrowLeft':
        this.moveLeft = false;
        break;
      case 'KeyD':
      case 'ArrowRight':
        this.moveRight = false;
        break;
    }
  };

  update(deltaTime: number): void {
    // Update camera rotation
    this.camera.rotation.set(this.pitch, this.yaw, 0, 'YXZ');

    // Calculate movement direction
    this.direction.set(0, 0, 0);

    if (this.moveForward) this.direction.z -= 1;
    if (this.moveBackward) this.direction.z += 1;
    if (this.moveLeft) this.direction.x -= 1;
    if (this.moveRight) this.direction.x += 1;

    this.direction.normalize();

    // Apply rotation to direction
    this.direction.applyQuaternion(this.camera.quaternion);

    // Update velocity
    this.velocity.x = this.direction.x * this.speed;
    this.velocity.z = this.direction.z * this.speed;

    // Update position
    this.camera.position.add(this.velocity.clone().multiplyScalar(deltaTime));
  }

  setSpeed(speed: number): void {
    this.speed = speed;
  }

  setSensitivity(sensitivity: number): void {
    this.mouseSensitivity = sensitivity;
  }
}
```

### 3. Third-Person Camera

```typescript
// cameras/ThirdPersonCamera.ts
import * as THREE from 'three';

export interface ThirdPersonCameraConfig {
  offset?: THREE.Vector3;
  lookAtOffset?: THREE.Vector3;
  smoothness?: number;
  minDistance?: number;
  maxDistance?: number;
}

export class ThirdPersonCamera {
  private camera: THREE.PerspectiveCamera;
  private target: THREE.Object3D;
  private currentPosition = new THREE.Vector3();
  private currentLookAt = new THREE.Vector3();

  private config: Required<ThirdPersonCameraConfig>;

  constructor(
    camera: THREE.PerspectiveCamera,
    target: THREE.Object3D,
    config: ThirdPersonCameraConfig = {}
  ) {
    this.camera = camera;
    this.target = target;

    this.config = {
      offset: config.offset || new THREE.Vector3(0, 5, -10),
      lookAtOffset: config.lookAtOffset || new THREE.Vector3(0, 1, 0),
      smoothness: config.smoothness ?? 0.1,
      minDistance: config.minDistance ?? 5,
      maxDistance: config.maxDistance ?? 20,
    };

    // Initialize current positions
    this.currentPosition.copy(this.camera.position);
    this.currentLookAt.copy(this.target.position).add(this.config.lookAtOffset);
  }

  update(): void {
    // Calculate ideal position
    const idealOffset = this.config.offset.clone();
    idealOffset.applyQuaternion(this.target.quaternion);
    const idealPosition = this.target.position.clone().add(idealOffset);

    // Calculate ideal lookAt
    const idealLookAt = this.target.position.clone().add(this.config.lookAtOffset);

    // Smooth camera position
    this.currentPosition.lerp(idealPosition, this.config.smoothness);
    this.currentLookAt.lerp(idealLookAt, this.config.smoothness);

    // Apply to camera
    this.camera.position.copy(this.currentPosition);
    this.camera.lookAt(this.currentLookAt);
  }

  setOffset(offset: THREE.Vector3): void {
    this.config.offset.copy(offset);
  }

  setLookAtOffset(offset: THREE.Vector3): void {
    this.config.lookAtOffset.copy(offset);
  }

  setSmoothness(smoothness: number): void {
    this.config.smoothness = smoothness;
  }
}
```

### 4. Cinematic Camera Paths

```typescript
// cameras/CinematicCamera.ts
import * as THREE from 'three';

export interface CameraKeyframe {
  position: THREE.Vector3;
  lookAt: THREE.Vector3;
  time: number;
}

export class CinematicCamera {
  private camera: THREE.PerspectiveCamera;
  private keyframes: CameraKeyframe[] = [];
  private currentTime = 0;
  private isPlaying = false;
  private loop = false;

  private curve: THREE.CatmullRomCurve3 | null = null;
  private lookAtCurve: THREE.CatmullRomCurve3 | null = null;

  constructor(camera: THREE.PerspectiveCamera) {
    this.camera = camera;
  }

  addKeyframe(position: THREE.Vector3, lookAt: THREE.Vector3, time: number): void {
    this.keyframes.push({ position, lookAt, time });
    this.keyframes.sort((a, b) => a.time - b.time);

    // Rebuild curves
    this.buildCurves();
  }

  private buildCurves(): void {
    if (this.keyframes.length < 2) return;

    const positions = this.keyframes.map((kf) => kf.position);
    const lookAts = this.keyframes.map((kf) => kf.lookAt);

    this.curve = new THREE.CatmullRomCurve3(positions);
    this.lookAtCurve = new THREE.CatmullRomCurve3(lookAts);
  }

  play(loop = false): void {
    this.isPlaying = true;
    this.loop = loop;
    this.currentTime = 0;
  }

  stop(): void {
    this.isPlaying = false;
  }

  update(deltaTime: number): void {
    if (!this.isPlaying || !this.curve || !this.lookAtCurve) return;

    this.currentTime += deltaTime;

    const duration = this.keyframes[this.keyframes.length - 1].time;

    if (this.currentTime > duration) {
      if (this.loop) {
        this.currentTime = 0;
      } else {
        this.stop();
        return;
      }
    }

    const t = this.currentTime / duration;

    const position = this.curve.getPoint(t);
    const lookAt = this.lookAtCurve.getPoint(t);

    this.camera.position.copy(position);
    this.camera.lookAt(lookAt);
  }

  clear(): void {
    this.keyframes = [];
    this.curve = null;
    this.lookAtCurve = null;
  }
}
```

## Usage Examples

```typescript
// Example 1: Orbit camera
import { OrbitCameraController } from './cameras/OrbitCameraController';

const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
const orbitControls = new OrbitCameraController(camera, renderer.domElement, {
  target: new THREE.Vector3(0, 0, 0),
  minDistance: 5,
  maxDistance: 50,
  enableDamping: true,
});

function animate() {
  orbitControls.update();
  renderer.render(scene, camera);
}

// Example 2: First-person camera
import { FirstPersonCamera } from './cameras/FirstPersonCamera';

const fpCamera = new FirstPersonCamera(camera, renderer.domElement);

function animate() {
  fpCamera.update(deltaTime);
  renderer.render(scene, camera);
}

// Example 3: Third-person camera
import { ThirdPersonCamera } from './cameras/ThirdPersonCamera';

const player = scene.getObjectByName('player')!;
const tpCamera = new ThirdPersonCamera(camera, player, {
  offset: new THREE.Vector3(0, 5, -10),
  smoothness: 0.1,
});

function animate() {
  tpCamera.update();
  renderer.render(scene, camera);
}

// Example 4: Cinematic camera
import { CinematicCamera } from './cameras/CinematicCamera';

const cinematic = new CinematicCamera(camera);

cinematic.addKeyframe(new THREE.Vector3(0, 5, 10), new THREE.Vector3(0, 0, 0), 0);
cinematic.addKeyframe(new THREE.Vector3(10, 5, 0), new THREE.Vector3(0, 0, 0), 2);
cinematic.addKeyframe(new THREE.Vector3(0, 5, -10), new THREE.Vector3(0, 0, 0), 4);

cinematic.play(true);

function animate() {
  cinematic.update(deltaTime);
  renderer.render(scene, camera);
}
```

## Checklist

- [ ] Choose camera type (orbit, first-person, third-person, cinematic)
- [ ] Implement input handling (mouse, touch, keyboard)
- [ ] Add smooth camera movement (lerp/slerp)
- [ ] Implement constraints (min/max distance, angle limits)
- [ ] Add damping for natural feel
- [ ] Test on target devices
- [ ] Optimize update loop
- [ ] Handle edge cases (gimbal lock, collision)
- [ ] Add camera shake effects (optional)
- [ ] Implement camera transitions
- [ ] Test with different aspect ratios

## Common Pitfalls

1. **Gimbal lock**: Use quaternions instead of Euler angles
2. **Not clamping pitch**: Camera flips upside down
3. **No smoothing**: Jerky camera movement
4. **Forgetting to update**: Camera doesn't move
5. **Not handling resize**: Aspect ratio breaks
6. **No constraints**: Camera goes anywhere
7. **Memory leaks**: Not removing event listeners on dispose

## Performance Tips

- Update camera only when needed (not every frame if static)
- Use lerp for smooth movement (more efficient than springs)
- Debounce resize events
- Cache frequently accessed values
- Use quaternions for rotation (faster than matrices)
- Implement frustum culling with camera frustum
- Profile camera updates in performance-critical sections

## Related Skills

- `threejs-scene-setup` - Scene initialization
- `react-three-fiber-setup` - React Three Fiber camera setup
- `input-system` - Input handling
- `touch-input-handling` - Touch controls


## Skill: `threejs-environment-maps`
*Source: GameStudio-main*

# Three.js Environment Maps

## When to Use

Use this skill when:
- Creating realistic reflections on materials
- Implementing IBL (Image-Based Lighting)
- Adding skyboxes to scenes
- Creating dynamic reflections (mirrors, water)
- Setting up reflection probes for interiors
- Building photorealistic rendering

## Core Principles

1. **IBL for Realism**: Environment maps provide realistic lighting
2. **PMREM Processing**: Prefilter for PBR materials
3. **Resolution Balance**: Quality vs performance
4. **Cube vs Equirectangular**: Choose appropriate format
5. **Dynamic Updates**: Only when necessary
6. **Compression**: Use compressed formats for production

## Implementation

### 1. Environment Map Manager

```typescript
// environment/EnvironmentMapManager.ts
import * as THREE from 'three';
import { RGBELoader } from 'three/examples/jsm/loaders/RGBELoader';
import { EXRLoader } from 'three/examples/jsm/loaders/EXRLoader';

export interface EnvironmentConfig {
  url: string;
  type: 'hdr' | 'exr' | 'cube';
  background?: boolean;
  backgroundBlurriness?: number;
  backgroundIntensity?: number;
  environmentIntensity?: number;
}

export class EnvironmentMapManager {
  private renderer: THREE.WebGLRenderer;
  private pmremGenerator: THREE.PMREMGenerator;
  private scene: THREE.Scene;
  private currentEnvMap: THREE.Texture | null = null;

  constructor(renderer: THREE.WebGLRenderer, scene: THREE.Scene) {
    this.renderer = renderer;
    this.scene = scene;
    this.pmremGenerator = new THREE.PMREMGenerator(renderer);
    this.pmremGenerator.compileEquirectangularShader();
  }

  async loadHDRI(config: EnvironmentConfig): Promise<THREE.Texture> {
    let texture: THREE.Texture;

    if (config.type === 'hdr') {
      const loader = new RGBELoader();
      texture = await loader.loadAsync(config.url);
    } else if (config.type === 'exr') {
      const loader = new EXRLoader();
      texture = await loader.loadAsync(config.url);
    } else {
      throw new Error('Unsupported environment map type');
    }

    // Generate PMREM
    const envMap = this.pmremGenerator.fromEquirectangular(texture).texture;

    // Clean up original texture
    texture.dispose();

    // Store reference
    this.currentEnvMap = envMap;

    // Apply to scene
    this.scene.environment = envMap;

    if (config.background) {
      this.scene.background = envMap;

      if (config.backgroundBlurriness !== undefined) {
        this.scene.backgroundBlurriness = config.backgroundBlurriness;
      }

      if (config.backgroundIntensity !== undefined) {
        this.scene.backgroundIntensity = config.backgroundIntensity;
      }
    }

    if (config.environmentIntensity !== undefined) {
      this.scene.environmentIntensity = config.environmentIntensity;
    }

    return envMap;
  }

  async loadCubeMap(urls: string[]): Promise<THREE.CubeTexture> {
    if (urls.length !== 6) {
      throw new Error('Cube map requires 6 images');
    }

    const loader = new THREE.CubeTextureLoader();
    const cubeTexture = await loader.loadAsync(urls);

    // Generate PMREM for PBR
    const envMap = this.pmremGenerator.fromCubemap(cubeTexture).texture;

    this.currentEnvMap = envMap;
    this.scene.environment = envMap;
    this.scene.background = cubeTexture;

    return cubeTexture;
  }

  setEnvironmentIntensity(intensity: number): void {
    this.scene.environmentIntensity = intensity;
  }

  setBackgroundBlurriness(blurriness: number): void {
    this.scene.backgroundBlurriness = blurriness;
  }

  setBackgroundIntensity(intensity: number): void {
    this.scene.backgroundIntensity = intensity;
  }

  removeEnvironment(): void {
    this.scene.environment = null;
    this.scene.background = null;

    if (this.currentEnvMap) {
      this.currentEnvMap.dispose();
      this.currentEnvMap = null;
    }
  }

  dispose(): void {
    this.pmremGenerator.dispose();

    if (this.currentEnvMap) {
      this.currentEnvMap.dispose();
    }
  }
}
```

### 2. Dynamic Environment Map (Reflection Probes)

```typescript
// environment/ReflectionProbe.ts
import * as THREE from 'three';

export class ReflectionProbe {
  private cubeCamera: THREE.CubeCamera;
  private renderTarget: THREE.WebGLCubeRenderTarget;
  private position: THREE.Vector3;
  private scene: THREE.Scene;
  private excludeObjects: THREE.Object3D[] = [];

  constructor(
    scene: THREE.Scene,
    renderer: THREE.WebGLRenderer,
    position: THREE.Vector3 = new THREE.Vector3(),
    resolution: number = 256
  ) {
    this.scene = scene;
    this.position = position;

    // Create render target
    this.renderTarget = new THREE.WebGLCubeRenderTarget(resolution, {
      format: THREE.RGBAFormat,
      generateMipmaps: true,
      minFilter: THREE.LinearMipmapLinearFilter,
    });

    // Create cube camera
    this.cubeCamera = new THREE.CubeCamera(0.1, 1000, this.renderTarget);
    this.cubeCamera.position.copy(position);
  }

  update(renderer: THREE.WebGLRenderer): void {
    // Hide objects that shouldn't be reflected
    const originalVisibility = new Map<THREE.Object3D, boolean>();

    this.excludeObjects.forEach((obj) => {
      originalVisibility.set(obj, obj.visible);
      obj.visible = false;
    });

    // Update cube camera
    this.cubeCamera.update(renderer, this.scene);

    // Restore visibility
    originalVisibility.forEach((visible, obj) => {
      obj.visible = visible;
    });
  }

  getTexture(): THREE.Texture {
    return this.renderTarget.texture;
  }

  setPosition(position: THREE.Vector3): void {
    this.position.copy(position);
    this.cubeCamera.position.copy(position);
  }

  excludeObject(object: THREE.Object3D): void {
    this.excludeObjects.push(object);
  }

  dispose(): void {
    this.renderTarget.dispose();
  }
}
```

### 3. Skybox Builder

```typescript
// environment/SkyboxBuilder.ts
import * as THREE from 'three';

export type SkyboxType = 'gradient' | 'procedural' | 'textured';

export class SkyboxBuilder {
  private scene: THREE.Scene;
  private skybox: THREE.Mesh | null = null;

  constructor(scene: THREE.Scene) {
    this.scene = scene;
  }

  createGradientSky(topColor: THREE.Color, bottomColor: THREE.Color): THREE.Mesh {
    const geometry = new THREE.SphereGeometry(500, 32, 15);

    const shader = {
      uniforms: {
        topColor: { value: topColor },
        bottomColor: { value: bottomColor },
        offset: { value: 0 },
        exponent: { value: 0.6 },
      },
      vertexShader: `
        varying vec3 vWorldPosition;
        void main() {
          vec4 worldPosition = modelMatrix * vec4(position, 1.0);
          vWorldPosition = worldPosition.xyz;
          gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
        }
      `,
      fragmentShader: `
        uniform vec3 topColor;
        uniform vec3 bottomColor;
        uniform float offset;
        uniform float exponent;
        varying vec3 vWorldPosition;
        void main() {
          float h = normalize(vWorldPosition + offset).y;
          gl_FragColor = vec4(mix(bottomColor, topColor, max(pow(max(h, 0.0), exponent), 0.0)), 1.0);
        }
      `,
      side: THREE.BackSide,
    };

    const material = new THREE.ShaderMaterial(shader);
    this.skybox = new THREE.Mesh(geometry, material);

    this.scene.add(this.skybox);
    return this.skybox;
  }

  createProceduralSky(): THREE.Mesh {
    const geometry = new THREE.SphereGeometry(500, 32, 15);

    const shader = {
      uniforms: {
        sunPosition: { value: new THREE.Vector3(0, 1, 0) },
        turbidity: { value: 10 },
        rayleigh: { value: 2 },
        mieCoefficient: { value: 0.005 },
        mieDirectionalG: { value: 0.8 },
      },
      vertexShader: `
        varying vec3 vWorldPosition;
        void main() {
          vec4 worldPosition = modelMatrix * vec4(position, 1.0);
          vWorldPosition = worldPosition.xyz;
          gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
        }
      `,
      fragmentShader: `
        uniform vec3 sunPosition;
        uniform float turbidity;
        uniform float rayleigh;
        uniform float mieCoefficient;
        uniform float mieDirectionalG;

        varying vec3 vWorldPosition;

        const vec3 up = vec3(0.0, 1.0, 0.0);

        vec3 totalRayleigh(vec3 lambda) {
          return (8.0 * pow(3.14159, 3.0) * pow(pow(1.00029, 2.0) - 1.0, 2.0) * (6.0 + 3.0 * 0.035)) /
                 (3.0 * 2.545e25 * pow(lambda, vec3(4.0))) * (1.0 + 0.035);
        }

        void main() {
          vec3 direction = normalize(vWorldPosition);
          float zenithAngle = acos(max(0.0, dot(up, direction)));

          vec3 lambda = vec3(680e-9, 550e-9, 450e-9);
          vec3 rayleighCoefficient = totalRayleigh(lambda);

          vec3 skyColor = vec3(0.5, 0.7, 1.0) * rayleigh;
          gl_FragColor = vec4(skyColor, 1.0);
        }
      `,
      side: THREE.BackSide,
    };

    const material = new THREE.ShaderMaterial(shader);
    this.skybox = new THREE.Mesh(geometry, material);

    this.scene.add(this.skybox);
    return this.skybox;
  }

  async createTexturedSky(urls: string[]): Promise<THREE.Mesh> {
    const loader = new THREE.CubeTextureLoader();
    const texture = await loader.loadAsync(urls);

    const geometry = new THREE.BoxGeometry(500, 500, 500);
    const material = new THREE.MeshBasicMaterial({
      envMap: texture,
      side: THREE.BackSide,
    });

    this.skybox = new THREE.Mesh(geometry, material);
    this.scene.add(this.skybox);

    return this.skybox;
  }

  updateGradientColors(topColor: THREE.Color, bottomColor: THREE.Color): void {
    if (this.skybox && this.skybox.material instanceof THREE.ShaderMaterial) {
      this.skybox.material.uniforms.topColor.value = topColor;
      this.skybox.material.uniforms.bottomColor.value = bottomColor;
    }
  }

  remove(): void {
    if (this.skybox) {
      this.scene.remove(this.skybox);
      this.skybox.geometry.dispose();

      if (Array.isArray(this.skybox.material)) {
        this.skybox.material.forEach((mat) => mat.dispose());
      } else {
        this.skybox.material.dispose();
      }

      this.skybox = null;
    }
  }
}
```

### 4. Environment Preset Library

```typescript
// environment/EnvironmentPresets.ts
export const EnvironmentPresets = {
  studio: {
    url: '/textures/env/studio.hdr',
    type: 'hdr' as const,
    background: true,
    backgroundBlurriness: 0.5,
    environmentIntensity: 1.0,
  },

  sunset: {
    url: '/textures/env/sunset.hdr',
    type: 'hdr' as const,
    background: true,
    backgroundBlurriness: 0.0,
    environmentIntensity: 1.2,
  },

  warehouse: {
    url: '/textures/env/warehouse.hdr',
    type: 'hdr' as const,
    background: true,
    backgroundBlurriness: 0.3,
    environmentIntensity: 0.8,
  },

  forest: {
    url: '/textures/env/forest.hdr',
    type: 'hdr' as const,
    background: true,
    backgroundBlurriness: 0.0,
    environmentIntensity: 1.0,
  },

  night: {
    url: '/textures/env/night.hdr',
    type: 'hdr' as const,
    background: true,
    backgroundBlurriness: 0.0,
    environmentIntensity: 0.3,
  },

  apartment: {
    url: '/textures/env/apartment.exr',
    type: 'exr' as const,
    background: false,
    environmentIntensity: 1.0,
  },
};
```

### 5. Real-time Reflection System

```typescript
// environment/ReflectionSystem.ts
import * as THREE from 'three';
import { ReflectionProbe } from './ReflectionProbe';

export class ReflectionSystem {
  private probes = new Map<string, ReflectionProbe>();
  private updateQueue: string[] = [];
  private updateInterval: number;
  private updateTimer = 0;

  constructor(private scene: THREE.Scene, updateIntervalSeconds: number = 0.1) {
    this.updateInterval = updateIntervalSeconds;
  }

  addProbe(
    id: string,
    renderer: THREE.WebGLRenderer,
    position: THREE.Vector3,
    resolution: number = 256
  ): ReflectionProbe {
    const probe = new ReflectionProbe(this.scene, renderer, position, resolution);
    this.probes.set(id, probe);
    this.updateQueue.push(id);
    return probe;
  }

  getProbe(id: string): ReflectionProbe | undefined {
    return this.probes.get(id);
  }

  update(renderer: THREE.WebGLRenderer, deltaTime: number): void {
    this.updateTimer += deltaTime;

    if (this.updateTimer >= this.updateInterval && this.updateQueue.length > 0) {
      // Update one probe per interval
      const probeId = this.updateQueue.shift()!;
      const probe = this.probes.get(probeId);

      if (probe) {
        probe.update(renderer);
      }

      // Re-add to queue for next update
      this.updateQueue.push(probeId);

      this.updateTimer = 0;
    }
  }

  removeProbe(id: string): void {
    const probe = this.probes.get(id);
    if (probe) {
      probe.dispose();
      this.probes.delete(id);

      // Remove from queue
      const index = this.updateQueue.indexOf(id);
      if (index !== -1) {
        this.updateQueue.splice(index, 1);
      }
    }
  }

  dispose(): void {
    this.probes.forEach((probe) => probe.dispose());
    this.probes.clear();
    this.updateQueue = [];
  }
}
```

## Usage Examples

```typescript
// Example 1: Load HDRI environment
import { EnvironmentMapManager } from './environment/EnvironmentMapManager';

const envManager = new EnvironmentMapManager(renderer, scene);

await envManager.loadHDRI({
  url: '/textures/env/studio.hdr',
  type: 'hdr',
  background: true,
  backgroundBlurriness: 0.5,
  environmentIntensity: 1.0,
});

// Example 2: Load cube map
const cubeUrls = [
  '/textures/skybox/px.jpg', // positive x
  '/textures/skybox/nx.jpg', // negative x
  '/textures/skybox/py.jpg', // positive y
  '/textures/skybox/ny.jpg', // negative y
  '/textures/skybox/pz.jpg', // positive z
  '/textures/skybox/nz.jpg', // negative z
];

await envManager.loadCubeMap(cubeUrls);

// Example 3: Dynamic reflections (mirror, water)
import { ReflectionProbe } from './environment/ReflectionProbe';

const mirrorProbe = new ReflectionProbe(scene, renderer, new THREE.Vector3(0, 1, 0), 512);

// Exclude the mirror itself from reflection
mirrorProbe.excludeObject(mirrorMesh);

function animate() {
  // Update probe (expensive, do sparingly)
  if (needsUpdate) {
    mirrorProbe.update(renderer);
  }

  // Apply to mirror material
  mirrorMaterial.envMap = mirrorProbe.getTexture();
}

// Example 4: Gradient skybox
import { SkyboxBuilder } from './environment/SkyboxBuilder';

const skyboxBuilder = new SkyboxBuilder(scene);

skyboxBuilder.createGradientSky(
  new THREE.Color(0x87ceeb), // Top color
  new THREE.Color(0xffffff)  // Bottom color
);

// Example 5: Reflection system for multiple probes
import { ReflectionSystem } from './environment/ReflectionSystem';

const reflectionSystem = new ReflectionSystem(scene, 0.1);

// Add probes at strategic locations
reflectionSystem.addProbe('lobby', renderer, new THREE.Vector3(0, 2, 0), 256);
reflectionSystem.addProbe('hallway', renderer, new THREE.Vector3(20, 2, 0), 256);

function animate() {
  // Update one probe per frame (round-robin)
  reflectionSystem.update(renderer, deltaTime);
}

// Example 6: Using presets
import { EnvironmentPresets } from './environment/EnvironmentPresets';

await envManager.loadHDRI(EnvironmentPresets.sunset);

// Later, change environment
await envManager.loadHDRI(EnvironmentPresets.warehouse);
```

## Checklist

- [ ] Choose environment map format (HDR, EXR, or cube)
- [ ] Load environment map with appropriate loader
- [ ] Generate PMREM for PBR materials
- [ ] Apply to scene.environment for IBL
- [ ] Optionally set as scene.background
- [ ] Configure backgroundBlurriness for softer backgrounds
- [ ] Set appropriate environmentIntensity
- [ ] Test reflections on metallic materials
- [ ] Optimize resolution (256-1024 for most cases)
- [ ] Compress environment maps for production
- [ ] Implement dynamic reflections only where needed
- [ ] Profile environment map updates

## Common Pitfalls

1. **Not using PMREM**: Materials look incorrect
2. **Too high resolution**: Performance issues
3. **Updating every frame**: Dynamic reflections are expensive
4. **Wrong format**: Use HDR/EXR for IBL, not JPG/PNG
5. **Mismatched intensity**: Environment too bright/dark
6. **Not excluding objects**: Self-reflection artifacts
7. **No compression**: Large file sizes

## Performance Tips

### Environment Map Resolution
- Mobile: 256-512px
- Desktop: 512-1024px
- High-end: 1024-2048px
- Rarely need >2048px

### Format Selection
- **HDR (.hdr)**: Best for IBL, good compression
- **EXR (.exr)**: Higher quality, larger files
- **Cube maps (6 images)**: Good browser support, easier to author

### Dynamic Reflections
- Update only when needed (not every frame)
- Use lower resolution (256px often sufficient)
- Round-robin update multiple probes
- Skip updates when off-screen
- Cache results when possible

### Optimization Strategies
- Precompute PMREM offline when possible
- Use basis/KTX2 compression for environment maps
- Share environment maps across scenes
- Disable dynamic reflections on mobile
- Use screen-space reflections for planar surfaces

### Mobile Considerations
- Limit to 256-512px resolution
- Avoid dynamic reflections entirely
- Use simpler skyboxes (gradient instead of textured)
- Lower environmentIntensity
- Consider disabling reflections on low-end devices

## Related Skills

- `threejs-pbr-materials` - Materials that use environment maps
- `threejs-lighting` - Lighting integration
- `threejs-texture-management` - Texture optimization
- `mobile-performance` - Mobile optimization

## References

- Three.js PMREMGenerator: https://threejs.org/docs/#api/en/extras/PMREMGenerator
- Three.js Environment: https://threejs.org/docs/#api/en/scenes/Scene.environment
- IBL Theory: https://learnopengl.com/PBR/IBL/Diffuse-irradiance
- HDRI Haven (free HDRIs): https://hdri-haven.com/


## Skill: `threejs-fog`
*Source: GameStudio-main*

# Three.js Fog and Atmospheric Effects

## When to Use

Use this skill when:
- Creating depth perception in outdoor scenes
- Implementing atmospheric effects (fog, mist, haze)
- Optimizing by hiding distant geometry
- Creating mood and ambiance
- Implementing weather effects
- Managing draw distance gracefully

## Core Principles

1. **Depth Cues**: Fog improves depth perception
2. **Performance**: Hides distant objects naturally
3. **Atmosphere**: Sets scene mood and tone
4. **Consistency**: Match fog color to background
5. **Type Selection**: Linear vs exponential based on needs
6. **Mobile Considerations**: Fog is cheap, use it!

## Implementation

### 1. Fog Manager

```typescript
// fog/FogManager.ts
import * as THREE from 'three';

export type FogType = 'none' | 'linear' | 'exponential' | 'exponential2';

export interface FogConfig {
  type: FogType;
  color: THREE.ColorRepresentation;
  near?: number;
  far?: number;
  density?: number;
}

export class FogManager {
  private scene: THREE.Scene;
  private currentType: FogType = 'none';

  constructor(scene: THREE.Scene) {
    this.scene = scene;
  }

  setFog(config: FogConfig): void {
    this.currentType = config.type;

    switch (config.type) {
      case 'none':
        this.scene.fog = null;
        break;

      case 'linear':
        this.scene.fog = new THREE.Fog(
          config.color,
          config.near ?? 1,
          config.far ?? 100
        );
        break;

      case 'exponential':
        this.scene.fog = new THREE.FogExp2(config.color, config.density ?? 0.01);
        break;

      case 'exponential2':
        this.scene.fog = new THREE.FogExp2(config.color, config.density ?? 0.005);
        break;
    }

    // Update background to match fog color
    this.scene.background = new THREE.Color(config.color);
  }

  updateFogColor(color: THREE.ColorRepresentation): void {
    if (this.scene.fog) {
      this.scene.fog.color.set(color);
      this.scene.background = new THREE.Color(color);
    }
  }

  updateLinearFog(near: number, far: number): void {
    if (this.scene.fog && this.scene.fog instanceof THREE.Fog) {
      this.scene.fog.near = near;
      this.scene.fog.far = far;
    }
  }

  updateExponentialFog(density: number): void {
    if (this.scene.fog && this.scene.fog instanceof THREE.FogExp2) {
      this.scene.fog.density = density;
    }
  }

  clear(): void {
    this.scene.fog = null;
    this.currentType = 'none';
  }

  getCurrentType(): FogType {
    return this.currentType;
  }
}
```

### 2. Fog Presets

```typescript
// fog/FogPresets.ts
import * as THREE from 'three';
import { FogConfig } from './FogManager';

export const FogPresets = {
  // Clear day
  clear: {
    type: 'linear' as const,
    color: 0x87ceeb,
    near: 100,
    far: 1000,
  } as FogConfig,

  // Light fog
  morning: {
    type: 'exponential' as const,
    color: 0xe6f2ff,
    density: 0.002,
  } as FogConfig,

  // Medium fog
  foggy: {
    type: 'exponential' as const,
    color: 0xcccccc,
    density: 0.01,
  } as FogConfig,

  // Dense fog
  heavyFog: {
    type: 'exponential2' as const,
    color: 0x999999,
    density: 0.015,
  } as FogConfig,

  // Dusk
  dusk: {
    type: 'linear' as const,
    color: 0xff6b35,
    near: 50,
    far: 300,
  } as FogConfig,

  // Night
  night: {
    type: 'exponential' as const,
    color: 0x1a1a2e,
    density: 0.008,
  } as FogConfig,

  // Underground/cave
  cave: {
    type: 'exponential2' as const,
    color: 0x0a0a0a,
    density: 0.05,
  } as FogConfig,

  // Desert haze
  desert: {
    type: 'linear' as const,
    color: 0xffd89b,
    near: 200,
    far: 800,
  } as FogConfig,

  // Underwater
  underwater: {
    type: 'exponential' as const,
    color: 0x006994,
    density: 0.02,
  } as FogConfig,

  // Toxic/pollution
  toxic: {
    type: 'exponential2' as const,
    color: 0x9acd32,
    density: 0.012,
  } as FogConfig,
};
```

### 3. Animated Fog

```typescript
// fog/AnimatedFog.ts
import * as THREE from 'three';

export class AnimatedFog {
  private scene: THREE.Scene;
  private baseColor: THREE.Color;
  private baseDensity: number;
  private time = 0;

  constructor(scene: THREE.Scene, color: THREE.ColorRepresentation, density: number) {
    this.scene = scene;
    this.baseColor = new THREE.Color(color);
    this.baseDensity = density;

    this.scene.fog = new THREE.FogExp2(color, density);
  }

  update(deltaTime: number): void {
    if (!this.scene.fog || !(this.scene.fog instanceof THREE.FogExp2)) return;

    this.time += deltaTime;

    // Pulse fog density
    const densityOffset = Math.sin(this.time * 0.5) * 0.003;
    this.scene.fog.density = this.baseDensity + densityOffset;

    // Subtle color shift
    const colorOffset = Math.sin(this.time * 0.2) * 0.1;
    this.scene.fog.color.setRGB(
      THREE.MathUtils.clamp(this.baseColor.r + colorOffset, 0, 1),
      THREE.MathUtils.clamp(this.baseColor.g + colorOffset, 0, 1),
      THREE.MathUtils.clamp(this.baseColor.b + colorOffset, 0, 1)
    );
  }

  setIntensity(intensity: number): void {
    this.baseDensity = intensity;
  }
}
```

### 4. Height Fog (Custom Shader)

```typescript
// fog/HeightFog.ts
import * as THREE from 'three';

export const HeightFogShader = {
  uniforms: {
    tDiffuse: { value: null },
    tDepth: { value: null },
    fogColor: { value: new THREE.Color(0xcccccc) },
    fogNear: { value: 1 },
    fogFar: { value: 100 },
    fogHeight: { value: 10 },
    fogFalloff: { value: 5 },
    cameraNear: { value: 0.1 },
    cameraFar: { value: 1000 },
  },

  vertexShader: `
    varying vec2 vUv;

    void main() {
      vUv = uv;
      gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
    }
  `,

  fragmentShader: `
    uniform sampler2D tDiffuse;
    uniform sampler2D tDepth;
    uniform vec3 fogColor;
    uniform float fogNear;
    uniform float fogFar;
    uniform float fogHeight;
    uniform float fogFalloff;
    uniform float cameraNear;
    uniform float cameraFar;

    varying vec2 vUv;

    float readDepth(sampler2D depthSampler, vec2 coord) {
      float fragCoordZ = texture2D(depthSampler, coord).x;
      float viewZ = perspectiveDepthToViewZ(fragCoordZ, cameraNear, cameraFar);
      return viewZToOrthographicDepth(viewZ, cameraNear, cameraFar);
    }

    float perspectiveDepthToViewZ(float invClipZ, float near, float far) {
      return (near * far) / ((far - near) * invClipZ - far);
    }

    float viewZToOrthographicDepth(float viewZ, float near, float far) {
      return (viewZ + near) / (near - far);
    }

    void main() {
      vec4 texel = texture2D(tDiffuse, vUv);
      float depth = readDepth(tDepth, vUv);

      // Calculate world Y position (approximate)
      float worldY = (1.0 - vUv.y) * fogHeight;

      // Height-based fog factor
      float heightFactor = 1.0 - clamp((worldY - fogHeight) / fogFalloff, 0.0, 1.0);

      // Distance-based fog factor
      float fogFactor = smoothstep(fogNear, fogFar, depth);

      // Combine factors
      float finalFogFactor = fogFactor * heightFactor;

      gl_FragColor = vec4(mix(texel.rgb, fogColor, finalFogFactor), texel.a);
    }
  `,
};
```

### 5. Weather System with Fog

```typescript
// fog/WeatherSystem.ts
import * as THREE from 'three';
import { FogManager, FogConfig } from './FogManager';

export type WeatherType = 'clear' | 'cloudy' | 'foggy' | 'rainy' | 'stormy';

export class WeatherSystem {
  private fogManager: FogManager;
  private currentWeather: WeatherType = 'clear';
  private transitionProgress = 0;
  private transitionDuration = 5; // Seconds

  private fromConfig: FogConfig | null = null;
  private toConfig: FogConfig | null = null;

  private weatherConfigs: Record<WeatherType, FogConfig> = {
    clear: {
      type: 'linear',
      color: 0x87ceeb,
      near: 100,
      far: 1000,
    },
    cloudy: {
      type: 'linear',
      color: 0xaaaaaa,
      near: 50,
      far: 500,
    },
    foggy: {
      type: 'exponential',
      color: 0xcccccc,
      density: 0.01,
    },
    rainy: {
      type: 'exponential',
      color: 0x666666,
      density: 0.005,
    },
    stormy: {
      type: 'exponential2',
      color: 0x333333,
      density: 0.015,
    },
  };

  constructor(fogManager: FogManager) {
    this.fogManager = fogManager;
  }

  setWeather(weather: WeatherType, immediate: boolean = false): void {
    const newConfig = this.weatherConfigs[weather];

    if (immediate) {
      this.fogManager.setFog(newConfig);
      this.currentWeather = weather;
    } else {
      // Start transition
      const currentFog = this.fogManager.getCurrentType();
      if (currentFog !== 'none') {
        this.fromConfig = { ...this.weatherConfigs[this.currentWeather] };
      }
      this.toConfig = newConfig;
      this.transitionProgress = 0;
    }
  }

  update(deltaTime: number): void {
    if (!this.toConfig) return;

    this.transitionProgress += deltaTime / this.transitionDuration;

    if (this.transitionProgress >= 1) {
      this.fogManager.setFog(this.toConfig);
      this.fromConfig = null;
      this.toConfig = null;
      return;
    }

    // Interpolate fog
    if (this.fromConfig && this.toConfig) {
      const t = this.transitionProgress;

      // Linear fog interpolation
      if (this.toConfig.type === 'linear') {
        const fromNear = this.fromConfig.near ?? 1;
        const fromFar = this.fromConfig.far ?? 100;
        const toNear = this.toConfig.near ?? 1;
        const toFar = this.toConfig.far ?? 100;

        const near = THREE.MathUtils.lerp(fromNear, toNear, t);
        const far = THREE.MathUtils.lerp(fromFar, toFar, t);

        this.fogManager.setFog({
          ...this.toConfig,
          near,
          far,
        });
      }
      // Exponential fog interpolation
      else if (this.toConfig.type === 'exponential' || this.toConfig.type === 'exponential2') {
        const fromDensity = this.fromConfig.density ?? 0.01;
        const toDensity = this.toConfig.density ?? 0.01;

        const density = THREE.MathUtils.lerp(fromDensity, toDensity, t);

        this.fogManager.setFog({
          ...this.toConfig,
          density,
        });
      }

      // Color interpolation
      const fromColor = new THREE.Color(this.fromConfig.color);
      const toColor = new THREE.Color(this.toConfig.color);
      const color = fromColor.lerp(toColor, t);

      this.fogManager.updateFogColor(color);
    }
  }

  getCurrentWeather(): WeatherType {
    return this.currentWeather;
  }
}
```

## Usage Examples

```typescript
// Example 1: Basic fog setup
import { FogManager } from './fog/FogManager';

const fogManager = new FogManager(scene);

// Linear fog (good for outdoor scenes)
fogManager.setFog({
  type: 'linear',
  color: 0x87ceeb,
  near: 50,
  far: 200,
});

// Example 2: Using presets
import { FogPresets } from './fog/FogPresets';

fogManager.setFog(FogPresets.morning);

// Example 3: Animated fog
import { AnimatedFog } from './fog/AnimatedFog';

const animatedFog = new AnimatedFog(scene, 0xcccccc, 0.01);

function animate() {
  animatedFog.update(deltaTime);
}

// Example 4: Weather system
import { WeatherSystem } from './fog/WeatherSystem';

const weatherSystem = new WeatherSystem(fogManager);

// Start with clear weather
weatherSystem.setWeather('clear', true);

// Change to foggy (with transition)
weatherSystem.setWeather('foggy', false);

function animate() {
  weatherSystem.update(deltaTime);
}

// Example 5: Dynamic fog based on player position
const fogManager = new FogManager(scene);
fogManager.setFog({ type: 'linear', color: 0x87ceeb, near: 10, far: 100 });

function animate() {
  // Update fog based on player height
  const playerHeight = player.position.y;
  const near = 10 + playerHeight * 5;
  const far = 100 + playerHeight * 20;

  fogManager.updateLinearFog(near, far);
}
```

## Checklist

- [ ] Choose fog type (linear vs exponential)
- [ ] Set fog color to match background/skybox
- [ ] Configure fog near/far or density
- [ ] Test fog visibility at different distances
- [ ] Ensure fog affects all materials
- [ ] Match fog color with ambient light
- [ ] Test on target devices
- [ ] Consider performance impact (minimal)
- [ ] Implement weather transitions if needed
- [ ] Add fog to skybox/background

## Common Pitfalls

1. **Mismatched colors**: Fog color doesn't match background
2. **Too dense**: Can't see anything
3. **Too sparse**: No visible effect
4. **Wrong fog type**: Exponential when linear needed
5. **Materials don't respect fog**: Check material.fog property
6. **Fog on UI**: UI elements should ignore fog
7. **Sudden visibility changes**: Use smooth transitions

## Performance Tips

### Fog is Cheap!
- Fog has minimal performance cost
- Built into Three.js material shaders
- No additional draw calls
- Works on all devices

### When to Use Each Type
- **Linear Fog**: Outdoor scenes, predictable fade
  - Clear start/end points
  - Good for optimizing draw distance
- **Exponential Fog**: More realistic atmosphere
  - Density-based (more natural looking)
  - Better for caves, underwater
- **Exponential² Fog**: Denser fog
  - Even more realistic
  - Slightly more expensive

### Optimization Strategies
- Use fog to hide pop-in of LOD transitions
- Match fog far distance to camera far plane
- Use fog to reduce draw distance naturally
- Cull objects beyond fog visibility

### Mobile Considerations
- Fog works great on mobile!
- Use it to reduce draw distance
- Prefer linear fog (slightly faster)
- Lower fog density on low-end devices

## Related Skills

- `threejs-scene-setup` - Scene and background setup
- `threejs-lighting` - Lighting integration with fog
- `threejs-postprocessing` - Advanced atmospheric effects
- `mobile-performance` - Mobile optimization

## References

- Three.js Fog: https://threejs.org/docs/#api/en/scenes/Fog
- Three.js FogExp2: https://threejs.org/docs/#api/en/scenes/FogExp2
- Atmospheric Scattering: https://developer.nvidia.com/gpugems/gpugems2/part-ii-shading-lighting-and-shadows/chapter-16-accurate-atmospheric-scattering


## Skill: `threejs-geometry-management`
*Source: GameStudio-main*

# Three.js Geometry Management

## When to Use

Use this skill when:
- Creating or modifying 3D geometry in Three.js
- Optimizing geometry for mobile performance
- Implementing instancing for repeated objects
- Building custom geometry procedurally
- Managing geometry memory and disposal

## Core Principles

1. **BufferGeometry Over Geometry**: Always use BufferGeometry for performance
2. **Attribute Efficiency**: Use typed arrays and minimize attribute count
3. **Instancing for Duplicates**: Use InstancedMesh for repeated geometry
4. **Indexed Geometry**: Share vertices with indices to reduce memory
5. **Dispose Properly**: Clean up geometry to prevent memory leaks
6. **LOD Strategy**: Use different detail levels based on distance

## Implementation

### 1. BufferGeometry Basics

```typescript
import * as THREE from 'three';

export class GeometryManager {
  private geometries = new Map<string, THREE.BufferGeometry>();

  /**
   * Create optimized box geometry with minimal vertices
   */
  createBox(width: number, height: number, depth: number, id?: string): THREE.BufferGeometry {
    const geometry = new THREE.BoxGeometry(width, height, depth);

    if (id) {
      this.geometries.set(id, geometry);
    }

    return geometry;
  }

  /**
   * Create custom geometry from vertex data
   */
  createCustomGeometry(
    vertices: Float32Array,
    indices?: Uint16Array | Uint32Array,
    normals?: Float32Array,
    uvs?: Float32Array
  ): THREE.BufferGeometry {
    const geometry = new THREE.BufferGeometry();

    // Position attribute (required)
    geometry.setAttribute('position', new THREE.BufferAttribute(vertices, 3));

    // Indices for vertex sharing
    if (indices) {
      geometry.setIndex(new THREE.BufferAttribute(indices, 1));
    }

    // Normal attribute for lighting
    if (normals) {
      geometry.setAttribute('normal', new THREE.BufferAttribute(normals, 3));
    } else {
      geometry.computeVertexNormals(); // Auto-generate if not provided
    }

    // UV attribute for textures
    if (uvs) {
      geometry.setAttribute('uv', new THREE.BufferAttribute(uvs, 2));
    }

    // Compute bounding sphere for frustum culling
    geometry.computeBoundingSphere();

    return geometry;
  }

  /**
   * Clone geometry efficiently
   */
  clone(geometry: THREE.BufferGeometry): THREE.BufferGeometry {
    return geometry.clone();
  }

  /**
   * Get or create cached geometry
   */
  getOrCreate(id: string, factory: () => THREE.BufferGeometry): THREE.BufferGeometry {
    if (this.geometries.has(id)) {
      return this.geometries.get(id)!;
    }

    const geometry = factory();
    this.geometries.set(id, geometry);
    return geometry;
  }

  /**
   * Dispose geometry and remove from cache
   */
  dispose(id: string): void {
    const geometry = this.geometries.get(id);
    if (geometry) {
      geometry.dispose();
      this.geometries.delete(id);
    }
  }

  /**
   * Dispose all geometries
   */
  disposeAll(): void {
    this.geometries.forEach(geometry => geometry.dispose());
    this.geometries.clear();
  }
}
```

### 2. Instanced Geometry

```typescript
export class InstancedGeometryManager {
  /**
   * Create instanced mesh for many identical objects
   */
  createInstanced(
    geometry: THREE.BufferGeometry,
    material: THREE.Material,
    count: number
  ): THREE.InstancedMesh {
    const mesh = new THREE.InstancedMesh(geometry, material, count);

    // Enable frustum culling per instance
    mesh.instanceMatrix.setUsage(THREE.DynamicDrawUsage);

    return mesh;
  }

  /**
   * Update single instance transform
   */
  updateInstance(
    mesh: THREE.InstancedMesh,
    index: number,
    position: THREE.Vector3,
    rotation: THREE.Euler,
    scale: THREE.Vector3
  ): void {
    const matrix = new THREE.Matrix4();
    matrix.compose(
      position,
      new THREE.Quaternion().setFromEuler(rotation),
      scale
    );

    mesh.setMatrixAt(index, matrix);
    mesh.instanceMatrix.needsUpdate = true;
  }

  /**
   * Bulk update instances (more efficient)
   */
  updateInstancesBulk(
    mesh: THREE.InstancedMesh,
    transforms: Array<{
      position: THREE.Vector3;
      rotation: THREE.Euler;
      scale: THREE.Vector3;
    }>
  ): void {
    const matrix = new THREE.Matrix4();
    const quaternion = new THREE.Quaternion();

    transforms.forEach((transform, index) => {
      quaternion.setFromEuler(transform.rotation);
      matrix.compose(transform.position, quaternion, transform.scale);
      mesh.setMatrixAt(index, matrix);
    });

    mesh.instanceMatrix.needsUpdate = true;
  }

  /**
   * Set instance color (requires instanceColor attribute)
   */
  setInstanceColor(mesh: THREE.InstancedMesh, index: number, color: THREE.Color): void {
    if (!mesh.instanceColor) {
      mesh.instanceColor = new THREE.InstancedBufferAttribute(
        new Float32Array(mesh.count * 3),
        3
      );
    }

    mesh.setColorAt(index, color);
    mesh.instanceColor.needsUpdate = true;
  }
}
```

### 3. Procedural Geometry

```typescript
export class ProceduralGeometry {
  /**
   * Create plane with custom subdivisions
   */
  createPlane(
    width: number,
    height: number,
    widthSegments: number,
    heightSegments: number
  ): THREE.BufferGeometry {
    const geometry = new THREE.PlaneGeometry(width, height, widthSegments, heightSegments);

    // Access position attribute for vertex manipulation
    const positions = geometry.attributes.position.array as Float32Array;

    // Example: Add wave deformation
    for (let i = 0; i < positions.length; i += 3) {
      const x = positions[i];
      const y = positions[i + 1];
      positions[i + 2] = Math.sin(x * 0.5) * Math.cos(y * 0.5) * 0.5;
    }

    geometry.computeVertexNormals();
    return geometry;
  }

  /**
   * Create heightmap terrain
   */
  createTerrain(
    width: number,
    depth: number,
    segmentsX: number,
    segmentsZ: number,
    heightData: Float32Array
  ): THREE.BufferGeometry {
    const geometry = new THREE.PlaneGeometry(width, depth, segmentsX, segmentsZ);
    geometry.rotateX(-Math.PI / 2);

    const positions = geometry.attributes.position.array as Float32Array;

    for (let i = 0; i < positions.length; i += 3) {
      const heightIndex = Math.floor(i / 3);
      if (heightIndex < heightData.length) {
        positions[i + 1] = heightData[heightIndex]; // Y is up
      }
    }

    geometry.computeVertexNormals();
    return geometry;
  }

  /**
   * Create custom shape with vertices
   */
  createShape(points: THREE.Vector2[]): THREE.BufferGeometry {
    const shape = new THREE.Shape(points);
    const geometry = new THREE.ShapeGeometry(shape);
    return geometry;
  }

  /**
   * Extrude 2D shape into 3D
   */
  extrudeShape(
    points: THREE.Vector2[],
    depth: number,
    bevelEnabled: boolean = false
  ): THREE.BufferGeometry {
    const shape = new THREE.Shape(points);

    const extrudeSettings: THREE.ExtrudeGeometryOptions = {
      depth,
      bevelEnabled,
      bevelThickness: bevelEnabled ? 0.1 : 0,
      bevelSize: bevelEnabled ? 0.1 : 0,
      bevelSegments: bevelEnabled ? 3 : 0,
    };

    return new THREE.ExtrudeGeometry(shape, extrudeSettings);
  }
}
```

### 4. Geometry Modification

```typescript
export class GeometryModifier {
  /**
   * Merge multiple geometries into one (reduces draw calls)
   */
  mergeGeometries(geometries: THREE.BufferGeometry[]): THREE.BufferGeometry {
    return THREE.BufferGeometryUtils.mergeGeometries(geometries);
  }

  /**
   * Simplify geometry (reduce vertex count)
   */
  simplify(geometry: THREE.BufferGeometry, targetVertexCount: number): THREE.BufferGeometry {
    // Note: Requires SimplifyModifier from three/examples
    // This is a placeholder for the concept
    const simplified = geometry.clone();

    // In practice, use:
    // import { SimplifyModifier } from 'three/examples/jsm/modifiers/SimplifyModifier';
    // const modifier = new SimplifyModifier();
    // return modifier.modify(geometry, targetVertexCount);

    return simplified;
  }

  /**
   * Apply matrix transformation to geometry
   */
  applyTransform(
    geometry: THREE.BufferGeometry,
    position: THREE.Vector3,
    rotation: THREE.Euler,
    scale: THREE.Vector3
  ): void {
    const matrix = new THREE.Matrix4();
    matrix.compose(
      position,
      new THREE.Quaternion().setFromEuler(rotation),
      scale
    );

    geometry.applyMatrix4(matrix);
  }

  /**
   * Center geometry at origin
   */
  center(geometry: THREE.BufferGeometry): void {
    geometry.center();
  }

  /**
   * Scale geometry to fit within bounds
   */
  scaleToFit(geometry: THREE.BufferGeometry, maxSize: number): void {
    geometry.computeBoundingBox();
    const boundingBox = geometry.boundingBox!;

    const size = new THREE.Vector3();
    boundingBox.getSize(size);

    const maxDimension = Math.max(size.x, size.y, size.z);
    const scale = maxSize / maxDimension;

    geometry.scale(scale, scale, scale);
  }
}
```

### 5. LOD (Level of Detail)

```typescript
export class LODManager {
  /**
   * Create LOD group with multiple detail levels
   */
  createLOD(
    geometries: THREE.BufferGeometry[],
    material: THREE.Material,
    distances: number[]
  ): THREE.LOD {
    const lod = new THREE.LOD();

    geometries.forEach((geometry, index) => {
      const mesh = new THREE.Mesh(geometry, material);
      lod.addLevel(mesh, distances[index] || 0);
    });

    return lod;
  }

  /**
   * Generate LOD levels automatically
   */
  generateLODLevels(
    geometry: THREE.BufferGeometry,
    levels: number[]
  ): THREE.BufferGeometry[] {
    return levels.map(level => {
      if (level === 1) return geometry.clone();

      // Create simplified versions
      const simplified = geometry.clone();
      // Apply simplification based on level (0.5 = half vertices, etc.)
      return simplified;
    });
  }
}
```

### 6. Memory Management

```typescript
export class GeometryPool<T extends THREE.BufferGeometry> {
  private available: T[] = [];
  private inUse = new Set<T>();

  constructor(
    private factory: () => T,
    private initialSize: number = 10
  ) {
    // Pre-allocate geometries
    for (let i = 0; i < initialSize; i++) {
      this.available.push(this.factory());
    }
  }

  acquire(): T {
    let geometry = this.available.pop();

    if (!geometry) {
      geometry = this.factory();
    }

    this.inUse.add(geometry);
    return geometry;
  }

  release(geometry: T): void {
    if (this.inUse.has(geometry)) {
      this.inUse.delete(geometry);
      this.available.push(geometry);
    }
  }

  dispose(): void {
    this.available.forEach(g => g.dispose());
    this.inUse.forEach(g => g.dispose());
    this.available = [];
    this.inUse.clear();
  }

  get poolSize(): number {
    return this.available.length + this.inUse.size;
  }
}
```

## Usage Examples

```typescript
// Create geometry manager
const geometryManager = new GeometryManager();

// Create and cache geometry
const boxGeo = geometryManager.getOrCreate('box', () =>
  geometryManager.createBox(1, 1, 1)
);

// Instanced rendering (100 cubes)
const instancedManager = new InstancedGeometryManager();
const material = new THREE.MeshStandardMaterial({ color: 0x00ff00 });
const instancedMesh = instancedManager.createInstanced(boxGeo, material, 100);

// Update instances
for (let i = 0; i < 100; i++) {
  instancedManager.updateInstance(
    instancedMesh,
    i,
    new THREE.Vector3(Math.random() * 10, Math.random() * 10, Math.random() * 10),
    new THREE.Euler(0, 0, 0),
    new THREE.Vector3(1, 1, 1)
  );
}

scene.add(instancedMesh);

// Object pooling
const geometryPool = new GeometryPool(() => new THREE.BoxGeometry(1, 1, 1), 20);
const geo1 = geometryPool.acquire();
// ... use geometry ...
geometryPool.release(geo1);

// Cleanup
geometryManager.disposeAll();
geometryPool.dispose();
```

## Checklist

- [ ] Use BufferGeometry instead of Geometry
- [ ] Use InstancedMesh for repeated objects (>50 instances)
- [ ] Implement indexed geometry to share vertices
- [ ] Compute bounding spheres for culling
- [ ] Cache frequently used geometries
- [ ] Implement geometry pooling for dynamic objects
- [ ] Use LOD for large/distant objects
- [ ] Dispose geometries when no longer needed
- [ ] Use typed arrays (Float32Array, Uint16Array)
- [ ] Minimize attribute count and size
- [ ] Merge static geometries to reduce draw calls
- [ ] Pre-allocate geometry for object pools

## Common Pitfalls

1. **Not disposing geometry**: Causes memory leaks
2. **Creating geometry in render loop**: Very expensive
3. **Too many draw calls**: Use instancing or merging
4. **High vertex count on mobile**: Use LOD or simplification
5. **Not computing normals**: Results in flat shading
6. **Forgetting to update instanceMatrix**: Instances won't move

## Performance Tips

- Use `InstancedMesh` for 50+ identical objects (10-100x faster)
- Merge static geometry with `BufferGeometryUtils.mergeGeometries()`
- Use `Uint16Array` for indices if vertex count < 65536
- Set `geometry.setUsage(THREE.StaticDrawUsage)` for unchanging geometry
- Pre-compute and cache procedural geometry
- Use geometry pooling for frequently created/destroyed objects
- Implement LOD to reduce vertex count at distance
- Keep vertex count under 10K per geometry on mobile

## Related Skills

- `threejs-instancing-advanced` - Instanced mesh creation and manipulation
- `threejs-performance-profiling` - General performance optimization
- `ecs-component-patterns` - Geometry component patterns
- `mobile-performance` - Mobile-specific optimizations


## Skill: `threejs-gltf-loading`
*Source: awesome-gamedev-agent-skills-main*

# three.js glTF loading

Loads `.gltf` / `.glb` models, including compressed geometry (DRACO, Meshopt) and textures
(KTX2), and plays their animation clips. Patterns target **r188**; an existing project keeps
its pinned release unless the user asks to upgrade. glTF is the runtime format to default
to: OBJ has no scene graph or animation, and FBX is heavy to parse in a browser.

## When to use

- Importing a model or character, inspecting its node hierarchy, playing or blending clips,
  spawning many copies of an animated enemy, or fixing a model that does not appear.
- Files are `.gltf` / `.glb`, or code imports `GLTFLoader`, `DRACOLoader` or `KTX2Loader`
  from `three/addons/loaders/...`.
- Not for the renderer, camera and loop (`threejs-scene-setup`), the model's lighting and
  materials (`threejs-materials-lighting`), or modelling and export settings in a DCC tool.

## Workflow

1. **Inspect the file before writing loader code** when `gltf-transform` is available:
   `npx @gltf-transform/cli inspect model.glb` lists meshes, extensions (for example
   `KHR_draco_mesh_compression`, `EXT_meshopt_compression`, `KHR_texture_basisu`), clips and
   texture sizes. Each listed compression extension needs its decoder attached.
2. **Load with `GLTFLoader`** (`loadAsync` in async code). The result has `gltf.scene`, the
   root `Object3D`, and `gltf.animations`, an `AnimationClip[]`.
3. **Add `gltf.scene` and frame it.** glTF units are metres; log names and bounds to find
   the parts code will control.
4. **One `AnimationMixer` per animated root**, actions from `mixer.clipAction(clip)`, and
   `mixer.update(seconds)` every frame.
5. **Attach decoders** for the extensions found in step 1. Since r185 `DRACOLoader` and
   `KTX2Loader` find their bundled decoder files without a path.
6. **Verify** with [Verify](#verify).

## Patterns

### 1. Load and frame a model

```js
import * as THREE from 'three';
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';

const gltf = await new GLTFLoader().loadAsync('assets/robot.glb');
const root = gltf.scene;
scene.add(root);

const box = new THREE.Box3().setFromObject(root);
console.log('size (m):', box.getSize(new THREE.Vector3()).toArray());
console.log('clips:', gltf.animations.map((c) => c.name));
```

### 2. Play a clip

```js
const timer = new THREE.Timer();            // THREE.Clock is deprecated since r183
const mixer = new THREE.AnimationMixer(gltf.scene);
const run = THREE.AnimationClip.findByName(gltf.animations, 'Run') ?? gltf.animations[0];
mixer.clipAction(run).play();

renderer.setAnimationLoop(() => {
  timer.update();
  mixer.update(timer.getDelta());           // seconds, not milliseconds
  renderer.render(scene, camera);
});
```

### 3. Cross-fade between clips

```js
const actions = Object.fromEntries(gltf.animations.map((c) => [c.name, mixer.clipAction(c)]));
let current = actions.Idle;
current.play();

function transitionTo(name, duration = 0.3) {
  const next = actions[name];
  if (!next || next === current) return;
  next.reset().play();                      // rewind and clear an old fade
  current.crossFadeTo(next, duration, false);
  current = next;
}
```

### 4. Compressed geometry and textures

```js
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
import { DRACOLoader, DRACO_GLTF_CONFIG } from 'three/addons/loaders/DRACOLoader.js';
import { KTX2Loader } from 'three/addons/loaders/KTX2Loader.js';
import { MeshoptDecoder } from 'three/addons/libs/meshopt_decoder.module.js';

const loader = new GLTFLoader()
  .setDRACOLoader(new DRACOLoader().setDecoderPath(DRACO_GLTF_CONFIG)) // glTF-only WASM build (r185+)
  .setKTX2Loader(new KTX2Loader().detectSupport(renderer))             // needs the renderer
  .setMeshoptDecoder(MeshoptDecoder);
// Share this one loader for every model so decoders and workers are created once.
```

On releases before r185, or when the host does not serve the bundled files, copy
`examples/jsm/libs/draco/` and `libs/basis/` from the installed `three` and pass those folders
to `setDecoderPath` / `setTranscoderPath`.

### 5. Find a named part

```js
const wheels = [];
gltf.scene.traverse((node) => {
  if (node.name.startsWith('Wheel')) wheels.push(node);
});
// In the loop: for (const w of wheels) w.rotation.x += dt * 4;
```

### 6. Shrink a model without losing the parts code needs

```bash
# Meshopt, WebP textures at most 1024 px; no flattening, named joins or instancing.
npx @gltf-transform/cli optimize in.glb out.glb \
  --compress meshopt --texture-compress webp --texture-size 1024 \
  --flatten false --join-named false --instance false
npx @gltf-transform/cli validate out.glb
```

`optimize` flattens the hierarchy and joins meshes, named ones included, by default. In a
model without animations it also replaces five or more nodes that use the same mesh
(identical copies count, because it deduplicates first) with one unnamed GPU-instanced node
(`EXT_mesh_gpu_instancing`). That cuts draw calls, but code that looks up `Wheel_FL` or
animates a door node then finds nothing. Keep the three flags above for any model that
code reaches into. Empty marker nodes (sockets, spawn points) are still pruned unless you
also pass `--join false --prune false`, and meshopt quantization moves the mesh of a named
node that has children onto a new unnamed child, so look that mesh up among the children.
The output needs `setMeshoptDecoder` (Pattern 4).

## Verify

1. **File check**: `npx @gltf-transform/cli validate model.glb` for each new or changed
   file; fix reported errors before debugging loader code.
2. **Build**: `npm run build` (or `npx tsc --noEmit`) passes.
3. **Runtime probe**. In a test entry point, expose `scene` and `mixer` on `window`
   (`Object.assign(window, { scene, mixer })`). Wait for the asset to load, then run the
   expression below through Playwright `page.evaluate`. Compare the result to a capture
   of the model in motion. Keep the test globals out of production.

```js
(async () => {
  const before = window.mixer?.time ?? null;
  await new Promise((r) => setTimeout(r, 500));
  const meshes = [];
  window.scene.traverse((o) => { if (o.isMesh) meshes.push(o.name || o.type); });
  return { meshes: meshes.length, mixerAdvanced: before !== null && window.mixer.time > before };
})();
```

   Expect a non-zero mesh count and `mixerAdvanced: true`, then check a screenshot for
   scale and orientation.

## Gotchas

- **Model loads but nothing shows** → PBR materials with no light or environment (see
  `threejs-materials-lighting`), or the scale is off by 100 (a centimetre export). Log the
  bounding box from Pattern 1.
- **`gltf` is undefined outside the callback** → `load` is asynchronous. Use `loadAsync`,
  or assign shared references inside the callback.
- **Animation never moves** → `mixer.update` is not called each frame, it is given
  milliseconds, or `play()` was never called.
- **404 for `draco_*` or `basis_*` files, or a decode error** → the decoder files are not
  served, or come from another three.js release. Serve the copies from the installed
  `three` and point the loader at them.
- **`No DRACOLoader instance provided`**, **`setKTX2Loader must be called before loading
  KTX2 textures`** or **`setMeshoptDecoder must be called before loading compressed files`**
  → the file uses `KHR_draco_mesh_compression`, `KHR_texture_basisu` or meshopt
  compression; attach the decoder (Pattern 4).
- **`.hasFeature() called before the backend is initialized`** → `KTX2Loader.detectSupport`
  ran on a `WebGPURenderer` before `await renderer.init()` finished.
- **Adding the same model twice moves it** → an `Object3D` has one parent. Clone it, and use
  `SkeletonUtils.clone` for skinned meshes (see the reference).
- **Clones animate together, or only one moves** → a plain `.clone()` shares the skeleton;
  use `SkeletonUtils.clone` and a separate mixer per clone.
- **Named parts vanish after `gltf-transform optimize`** → the default flatten, join and
  instance steps merged them. Re-run with `--flatten false --join-named false --instance false`.
- **Baked offsets fight runtime control** → exporters can bake scale or rotation into child
  nodes. Dump names and local transforms first; re-parent a part under a fresh `Object3D`
  for a clean pivot, or ask for a re-export with applied transforms.

## References

- Read [`references/loaders-and-animation.md`](references/loaders-and-animation.md) for a
  `LoadingManager` progress bar across many loaders, spawning many animated enemies with
  `SkeletonUtils.clone`, `AnimationAction` looping and blending detail, decoder hosting
  notes, and exporter checklists to hand to an artist.

## Related skills

- `threejs-scene-setup`: renderer, camera and loop.
- `threejs-materials-lighting`: lighting and environment so PBR models look right.
- `create-game-assets`: briefing, sourcing and checking the 3D assets themselves.
- `fps-shooter`: a 3D genre that builds on these skills.

## Version notes

Last verified: 2026-12-27 against three r188 (npm `three@0.188.0`, published 2026-12-21).
`@gltf-transform/cli` 4.5.1 was checked 2026-11-30 and is still the latest release.

- r185: `DRACOLoader` and `KTX2Loader` default to their bundled decoder folders;
  `DRACO_GLTF_CONFIG` added; `DRACOLoader.setDecoderConfig()` deprecated (removal planned
  for r194). r183: `KHR_meshopt_compression` supported next to `EXT_meshopt_compression`.
  r181: `KTX2Loader.detectSupportAsync()` deprecated.
- r188 ships the same DRACO and Basis decoder files as r187 and needs no change here. The
  patterns loaded DRACO, KTX2 with Meshopt, and an animated, cloned character on both.
- gltf-transform 4.5.1 `optimize` defaults: `--compress meshopt`, `--flatten true`,
  `--join true`, `--join-named true`, `--instance true` (`--instance-min 5`),
  `--simplify true`, `--texture-compress auto`, `--texture-size 2048`.
  `--texture-compress ktx2` needs the `ktx` command from KTX-Software 4.4.0 or newer on
  `PATH`.
- Sources: [r188 release notes](https://github.com/mrdoob/three.js/releases/tag/r188),
  [r188 DRACOLoader.js](https://github.com/mrdoob/three.js/blob/r188/examples/jsm/loaders/DRACOLoader.js),
  [r188 GLTFLoader.js](https://github.com/mrdoob/three.js/blob/r188/examples/jsm/loaders/GLTFLoader.js),
  [glTF Transform CLI](https://gltf-transform.dev/cli), `npx @gltf-transform/cli optimize --help`.


## Skill: `threejs-instancing-advanced`
*Source: GameStudio-main*

# Three.js Advanced Instancing

## When to Use

Use this skill when:
- Rendering many identical objects (100+)
- Optimizing draw calls
- Creating crowds, forests, particle systems
- Implementing procedural generation
- Building large-scale environments
- Need individual instance control

## Core Principles

1. **Single Draw Call**: All instances in one call
2. **GPU Transforms**: Matrices calculated on GPU
3. **Dynamic Updates**: Update only what changed
4. **Custom Attributes**: Per-instance data
5. **Frustum Culling**: Hide off-screen instances
6. **LOD Integration**: Multiple detail levels

## Implementation

### 1. Advanced Instanced Mesh Manager

```typescript
// instancing/InstancedMeshManager.ts
import * as THREE from 'three';

export interface InstanceData {
  position: THREE.Vector3;
  rotation: THREE.Euler;
  scale: THREE.Vector3;
  color?: THREE.Color;
  visible?: boolean;
}

export class InstancedMeshManager {
  private mesh: THREE.InstancedMesh;
  private dummy = new THREE.Object3D();
  private count: number;
  private visibilityArray: boolean[];

  // Custom attributes
  private colorAttribute?: THREE.InstancedBufferAttribute;
  private hasCustomColors: boolean;

  constructor(
    geometry: THREE.BufferGeometry,
    material: THREE.Material,
    count: number,
    useCustomColors: boolean = false
  ) {
    this.count = count;
    this.hasCustomColors = useCustomColors;
    this.visibilityArray = new Array(count).fill(true);

    this.mesh = new THREE.InstancedMesh(geometry, material, count);

    // Add custom color attribute if needed
    if (useCustomColors) {
      const colors = new Float32Array(count * 3);
      this.colorAttribute = new THREE.InstancedBufferAttribute(colors, 3);
      this.mesh.instanceColor = this.colorAttribute;
    }

    // Initialize all instances at origin (invisible by default)
    for (let i = 0; i < count; i++) {
      this.dummy.position.set(0, -10000, 0);
      this.dummy.updateMatrix();
      this.mesh.setMatrixAt(i, this.dummy.matrix);
    }

    this.mesh.instanceMatrix.needsUpdate = true;
  }

  setInstance(index: number, data: InstanceData): void {
    if (index >= this.count) return;

    // Set transform
    this.dummy.position.copy(data.position);
    this.dummy.rotation.copy(data.rotation);
    this.dummy.scale.copy(data.scale);
    this.dummy.updateMatrix();

    this.mesh.setMatrixAt(index, this.dummy.matrix);

    // Set color if provided
    if (data.color && this.colorAttribute) {
      this.colorAttribute.setXYZ(index, data.color.r, data.color.g, data.color.b);
    }

    // Track visibility
    if (data.visible !== undefined) {
      this.visibilityArray[index] = data.visible;

      if (!data.visible) {
        // Move far away to hide
        this.dummy.position.set(0, -10000, 0);
        this.dummy.updateMatrix();
        this.mesh.setMatrixAt(index, this.dummy.matrix);
      }
    }
  }

  updateInstanceTransform(
    index: number,
    position?: THREE.Vector3,
    rotation?: THREE.Euler,
    scale?: THREE.Vector3
  ): void {
    if (index >= this.count) return;

    // Get current matrix
    this.mesh.getMatrixAt(index, this.dummy.matrix);
    this.dummy.matrix.decompose(this.dummy.position, this.dummy.quaternion, this.dummy.scale);

    // Update provided values
    if (position) this.dummy.position.copy(position);
    if (rotation) this.dummy.rotation.copy(rotation);
    if (scale) this.dummy.scale.copy(scale);

    this.dummy.updateMatrix();
    this.mesh.setMatrixAt(index, this.dummy.matrix);
  }

  updateInstanceColor(index: number, color: THREE.Color): void {
    if (index >= this.count || !this.colorAttribute) return;

    this.colorAttribute.setXYZ(index, color.r, color.g, color.b);
    this.colorAttribute.needsUpdate = true;
  }

  setInstanceVisible(index: number, visible: boolean): void {
    if (index >= this.count) return;

    this.visibilityArray[index] = visible;

    if (!visible) {
      // Move far away
      this.dummy.position.set(0, -10000, 0);
      this.dummy.updateMatrix();
      this.mesh.setMatrixAt(index, this.dummy.matrix);
      this.mesh.instanceMatrix.needsUpdate = true;
    }
  }

  commitUpdates(): void {
    this.mesh.instanceMatrix.needsUpdate = true;

    if (this.colorAttribute) {
      this.colorAttribute.needsUpdate = true;
    }
  }

  getInstanceTransform(index: number): {
    position: THREE.Vector3;
    rotation: THREE.Euler;
    scale: THREE.Vector3;
  } {
    this.mesh.getMatrixAt(index, this.dummy.matrix);
    this.dummy.matrix.decompose(this.dummy.position, this.dummy.quaternion, this.dummy.scale);

    return {
      position: this.dummy.position.clone(),
      rotation: this.dummy.rotation.clone(),
      scale: this.dummy.scale.clone(),
    };
  }

  getMesh(): THREE.InstancedMesh {
    return this.mesh;
  }

  getCount(): number {
    return this.count;
  }

  dispose(): void {
    this.mesh.dispose();
  }
}
```

### 2. Dynamic Instance Pool

```typescript
// instancing/InstancePool.ts
import * as THREE from 'three';

export class InstancePool {
  private mesh: THREE.InstancedMesh;
  private availableIndices: number[] = [];
  private activeInstances = new Map<number, boolean>();
  private dummy = new THREE.Object3D();
  private maxCount: number;

  constructor(geometry: THREE.BufferGeometry, material: THREE.Material, maxCount: number) {
    this.maxCount = maxCount;
    this.mesh = new THREE.InstancedMesh(geometry, material, maxCount);

    // Initialize all as available
    for (let i = 0; i < maxCount; i++) {
      this.availableIndices.push(i);

      // Hide all instances initially
      this.dummy.position.set(0, -10000, 0);
      this.dummy.updateMatrix();
      this.mesh.setMatrixAt(i, this.dummy.matrix);
    }

    this.mesh.instanceMatrix.needsUpdate = true;
  }

  request(): number | null {
    if (this.availableIndices.length === 0) {
      console.warn('Instance pool exhausted');
      return null;
    }

    const index = this.availableIndices.pop()!;
    this.activeInstances.set(index, true);
    return index;
  }

  release(index: number): void {
    if (!this.activeInstances.has(index)) return;

    this.activeInstances.delete(index);
    this.availableIndices.push(index);

    // Hide instance
    this.dummy.position.set(0, -10000, 0);
    this.dummy.updateMatrix();
    this.mesh.setMatrixAt(index, this.dummy.matrix);
    this.mesh.instanceMatrix.needsUpdate = true;
  }

  updateInstance(
    index: number,
    position: THREE.Vector3,
    rotation: THREE.Euler,
    scale: THREE.Vector3
  ): void {
    if (!this.activeInstances.has(index)) return;

    this.dummy.position.copy(position);
    this.dummy.rotation.copy(rotation);
    this.dummy.scale.copy(scale);
    this.dummy.updateMatrix();

    this.mesh.setMatrixAt(index, this.dummy.matrix);
    this.mesh.instanceMatrix.needsUpdate = true;
  }

  getMesh(): THREE.InstancedMesh {
    return this.mesh;
  }

  getActiveCount(): number {
    return this.activeInstances.size;
  }

  getAvailableCount(): number {
    return this.availableIndices.length;
  }

  dispose(): void {
    this.mesh.dispose();
    this.activeInstances.clear();
    this.availableIndices = [];
  }
}
```

### 3. Instanced LOD System

```typescript
// instancing/InstancedLOD.ts
import * as THREE from 'three';

export interface LODLevel {
  geometry: THREE.BufferGeometry;
  distance: number;
}

export class InstancedLOD {
  private levels: Map<number, THREE.InstancedMesh> = new Map();
  private material: THREE.Material;
  private distances: number[];
  private count: number;
  private camera: THREE.Camera;
  private scene: THREE.Scene;

  private instancePositions: THREE.Vector3[];
  private dummy = new THREE.Object3D();

  constructor(
    scene: THREE.Scene,
    camera: THREE.Camera,
    material: THREE.Material,
    lodLevels: LODLevel[],
    count: number
  ) {
    this.scene = scene;
    this.camera = camera;
    this.material = material;
    this.count = count;
    this.distances = lodLevels.map((level) => level.distance).sort((a, b) => a - b);
    this.instancePositions = [];

    // Create instanced mesh for each LOD level
    lodLevels.forEach((level, index) => {
      const mesh = new THREE.InstancedMesh(level.geometry, material, count);
      mesh.frustumCulled = false; // We handle culling manually

      // Hide all instances initially
      for (let i = 0; i < count; i++) {
        this.dummy.position.set(0, -10000, 0);
        this.dummy.updateMatrix();
        mesh.setMatrixAt(i, this.dummy.matrix);
      }

      mesh.instanceMatrix.needsUpdate = true;

      this.levels.set(index, mesh);
      this.scene.add(mesh);
    });
  }

  setInstance(index: number, position: THREE.Vector3, rotation: THREE.Euler, scale: THREE.Vector3): void {
    if (index >= this.count) return;

    // Store position for distance calculation
    if (!this.instancePositions[index]) {
      this.instancePositions[index] = position.clone();
    } else {
      this.instancePositions[index].copy(position);
    }

    // Set transform on all LOD levels
    this.dummy.position.copy(position);
    this.dummy.rotation.copy(rotation);
    this.dummy.scale.copy(scale);
    this.dummy.updateMatrix();

    this.levels.forEach((mesh) => {
      mesh.setMatrixAt(index, this.dummy.matrix);
    });
  }

  update(): void {
    const cameraPosition = this.camera.position;

    // Calculate distances and determine LOD level for each instance
    const lodAssignments = new Array(this.count).fill(-1);

    for (let i = 0; i < this.count; i++) {
      if (!this.instancePositions[i]) continue;

      const distance = cameraPosition.distanceTo(this.instancePositions[i]);

      // Determine LOD level
      let lodLevel = this.levels.size - 1; // Start with lowest detail

      for (let j = 0; j < this.distances.length; j++) {
        if (distance < this.distances[j]) {
          lodLevel = j;
          break;
        }
      }

      lodAssignments[i] = lodLevel;
    }

    // Update visibility for each LOD level
    this.levels.forEach((mesh, levelIndex) => {
      for (let i = 0; i < this.count; i++) {
        if (lodAssignments[i] === levelIndex) {
          // Visible at this LOD
          if (this.instancePositions[i]) {
            mesh.getMatrixAt(i, this.dummy.matrix);
            // Matrix already set, just ensure it's not hidden
          }
        } else {
          // Hidden at this LOD
          this.dummy.position.set(0, -10000, 0);
          this.dummy.updateMatrix();
          mesh.setMatrixAt(i, this.dummy.matrix);
        }
      }

      mesh.instanceMatrix.needsUpdate = true;
    });
  }

  dispose(): void {
    this.levels.forEach((mesh) => {
      this.scene.remove(mesh);
      mesh.dispose();
    });

    this.levels.clear();
  }
}
```

### 4. Frustum Culling for Instances

```typescript
// instancing/InstanceFrustumCulling.ts
import * as THREE from 'three';

export class InstanceFrustumCulling {
  private mesh: THREE.InstancedMesh;
  private camera: THREE.Camera;
  private frustum = new THREE.Frustum();
  private projScreenMatrix = new THREE.Matrix4();
  private dummy = new THREE.Object3D();

  private instanceBounds: THREE.Box3[] = [];
  private originalMatrices: THREE.Matrix4[] = [];

  constructor(mesh: THREE.InstancedMesh, camera: THREE.Camera) {
    this.mesh = mesh;
    this.camera = camera;

    // Calculate bounding box for each instance
    const count = mesh.count;
    const boundingBox = new THREE.Box3().setFromBufferAttribute(
      mesh.geometry.attributes.position as THREE.BufferAttribute
    );

    for (let i = 0; i < count; i++) {
      mesh.getMatrixAt(i, this.dummy.matrix);
      const instanceBox = boundingBox.clone().applyMatrix4(this.dummy.matrix);
      this.instanceBounds.push(instanceBox);
      this.originalMatrices.push(this.dummy.matrix.clone());
    }
  }

  update(): void {
    // Update frustum
    this.projScreenMatrix.multiplyMatrices(
      this.camera.projectionMatrix,
      this.camera.matrixWorldInverse
    );
    this.frustum.setFromProjectionMatrix(this.projScreenMatrix);

    // Check each instance
    for (let i = 0; i < this.mesh.count; i++) {
      const box = this.instanceBounds[i];

      if (this.frustum.intersectsBox(box)) {
        // Visible - restore original matrix
        this.mesh.setMatrixAt(i, this.originalMatrices[i]);
      } else {
        // Not visible - hide
        this.dummy.position.set(0, -10000, 0);
        this.dummy.updateMatrix();
        this.mesh.setMatrixAt(i, this.dummy.matrix);
      }
    }

    this.mesh.instanceMatrix.needsUpdate = true;
  }

  updateInstanceBounds(index: number): void {
    if (index >= this.mesh.count) return;

    const boundingBox = new THREE.Box3().setFromBufferAttribute(
      this.mesh.geometry.attributes.position as THREE.BufferAttribute
    );

    this.mesh.getMatrixAt(index, this.dummy.matrix);
    this.originalMatrices[index].copy(this.dummy.matrix);

    const instanceBox = boundingBox.clone().applyMatrix4(this.dummy.matrix);
    this.instanceBounds[index].copy(instanceBox);
  }
}
```

## Usage Examples

```typescript
// Example 1: Basic instanced mesh manager
import { InstancedMeshManager } from './instancing/InstancedMeshManager';

const geometry = new THREE.BoxGeometry(1, 1, 1);
const material = new THREE.MeshStandardMaterial({ color: 0xff0000 });

const manager = new InstancedMeshManager(geometry, material, 1000, true);

// Set instances
for (let i = 0; i < 100; i++) {
  manager.setInstance(i, {
    position: new THREE.Vector3(i * 2, 0, 0),
    rotation: new THREE.Euler(0, 0, 0),
    scale: new THREE.Vector3(1, 1, 1),
    color: new THREE.Color(Math.random(), Math.random(), Math.random()),
    visible: true,
  });
}

manager.commitUpdates();
scene.add(manager.getMesh());

// Example 2: Dynamic instance pool
import { InstancePool } from './instancing/InstancePool';

const pool = new InstancePool(geometry, material, 500);
scene.add(pool.getMesh());

// Request instance
const instanceId = pool.request();

if (instanceId !== null) {
  pool.updateInstance(
    instanceId,
    new THREE.Vector3(10, 0, 0),
    new THREE.Euler(0, 0, 0),
    new THREE.Vector3(1, 1, 1)
  );
}

// Release when done
pool.release(instanceId);

// Example 3: Instanced LOD
import { InstancedLOD } from './instancing/InstancedLOD';

const lodLevels = [
  { geometry: highDetailGeometry, distance: 10 },
  { geometry: mediumDetailGeometry, distance: 50 },
  { geometry: lowDetailGeometry, distance: 100 },
];

const instancedLOD = new InstancedLOD(scene, camera, material, lodLevels, 500);

// Set instances
for (let i = 0; i < 500; i++) {
  instancedLOD.setInstance(
    i,
    new THREE.Vector3(Math.random() * 200 - 100, 0, Math.random() * 200 - 100),
    new THREE.Euler(0, 0, 0),
    new THREE.Vector3(1, 1, 1)
  );
}

function animate() {
  instancedLOD.update(); // Switch LOD based on distance
  renderer.render(scene, camera);
}

// Example 4: Frustum culling
import { InstanceFrustumCulling } from './instancing/InstanceFrustumCulling';

const culling = new InstanceFrustumCulling(instancedMesh, camera);

function animate() {
  culling.update(); // Hide instances outside frustum
  renderer.render(scene, camera);
}
```

## Checklist

- [ ] Use InstancedMesh for 100+ identical objects
- [ ] Initialize all instances (even if hidden)
- [ ] Set instanceMatrix.needsUpdate after changes
- [ ] Use custom attributes for per-instance data
- [ ] Implement instance pooling for dynamic objects
- [ ] Add LOD for distant instances
- [ ] Implement frustum culling for large counts
- [ ] Profile draw calls (should be 1 per InstancedMesh)
- [ ] Test on target devices
- [ ] Monitor instance count limits

## Common Pitfalls

1. **Not setting needsUpdate**: Changes don't appear
2. **Updating every frame**: Expensive matrix updates
3. **Too many instances**: GPU memory limit
4. **No visibility culling**: Rendering off-screen instances
5. **Creating new matrices**: Cache and reuse
6. **Geometry not shared**: Defeats purpose of instancing
7. **Material not shared**: Multiple draw calls

## Performance Tips

### Instance Counts
- Mobile: 100-1000 instances
- Desktop: 1000-10000 instances
- High-end: 10000-100000+ instances

### Update Strategies
- **Static**: Set once, never update
- **Batch**: Update many at once, then commit
- **Sparse**: Only update changed instances
- **Pooled**: Reuse instances dynamically

### Memory Optimization
- Share geometry across instance groups
- Share materials when possible
- Use lower precision for matrices (Float32 vs Float64)
- Compress custom attributes

### Culling Strategies
- Frustum culling: Hide off-screen
- Distance culling: Hide very distant
- LOD: Lower detail at distance
- Occlusion culling: Hide blocked instances

### Mobile Considerations
- Limit to 500-1000 instances
- Use simpler geometry
- Implement aggressive culling
- Use lower LOD distances
- Monitor memory usage

## Related Skills

- `threejs-geometry-management` - Geometry optimization
- `threejs-performance-profiling` - Performance monitoring
- `mobile-performance` - Mobile optimization
- `threejs-particles` - Particle instancing

## References

- Three.js InstancedMesh: https://threejs.org/docs/#api/en/objects/InstancedMesh
- Instancing Examples: https://threejs.org/examples/?q=instance
- GPU Instancing: https://webgl2fundamentals.org/webgl/lessons/webgl-instanced-drawing.html


## Skill: `threejs-lighting`
*Source: GameStudio-main*

# Three.js Lighting

## When to Use

Use this skill when:
- Setting up scene lighting
- Creating realistic lighting environments
- Implementing dynamic lighting
- Optimizing light performance
- Creating day/night cycles
- Implementing volumetric lighting

## Core Principles

1. **Layered Lighting**: Combine multiple light types
2. **Performance**: Limit active lights (<8 for mobile)
3. **Realism**: Use physically-based lighting values
4. **Optimization**: Bake static lights when possible
5. **Color Temperature**: Use realistic color temperatures
6. **Intensity**: Scale with inverse square law for realism

## Implementation

### 1. Light Manager

```typescript
// lights/LightManager.ts
import * as THREE from 'three';

export interface LightConfig {
  color?: number | string;
  intensity?: number;
  position?: THREE.Vector3;
  target?: THREE.Vector3;
  castShadow?: boolean;
}

export class LightManager {
  private scene: THREE.Scene;
  private lights = new Map<string, THREE.Light>();

  constructor(scene: THREE.Scene) {
    this.scene = scene;
  }

  addAmbientLight(id: string, config: LightConfig = {}): THREE.AmbientLight {
    const light = new THREE.AmbientLight(
      config.color ?? 0xffffff,
      config.intensity ?? 0.5
    );

    this.lights.set(id, light);
    this.scene.add(light);

    return light;
  }

  addDirectionalLight(id: string, config: LightConfig = {}): THREE.DirectionalLight {
    const light = new THREE.DirectionalLight(
      config.color ?? 0xffffff,
      config.intensity ?? 1
    );

    if (config.position) {
      light.position.copy(config.position);
    }

    if (config.target) {
      light.target.position.copy(config.target);
      this.scene.add(light.target);
    }

    if (config.castShadow) {
      light.castShadow = true;
      light.shadow.mapSize.width = 2048;
      light.shadow.mapSize.height = 2048;
      light.shadow.camera.near = 0.5;
      light.shadow.camera.far = 500;
      light.shadow.camera.left = -50;
      light.shadow.camera.right = 50;
      light.shadow.camera.top = 50;
      light.shadow.camera.bottom = -50;
    }

    this.lights.set(id, light);
    this.scene.add(light);

    return light;
  }

  addPointLight(id: string, config: LightConfig & { distance?: number; decay?: number } = {}): THREE.PointLight {
    const light = new THREE.PointLight(
      config.color ?? 0xffffff,
      config.intensity ?? 1,
      config.distance ?? 0,
      config.decay ?? 2
    );

    if (config.position) {
      light.position.copy(config.position);
    }

    if (config.castShadow) {
      light.castShadow = true;
      light.shadow.mapSize.width = 1024;
      light.shadow.mapSize.height = 1024;
      light.shadow.camera.near = 0.5;
      light.shadow.camera.far = 500;
    }

    this.lights.set(id, light);
    this.scene.add(light);

    return light;
  }

  addSpotLight(
    id: string,
    config: LightConfig & {
      distance?: number;
      angle?: number;
      penumbra?: number;
      decay?: number;
    } = {}
  ): THREE.SpotLight {
    const light = new THREE.SpotLight(
      config.color ?? 0xffffff,
      config.intensity ?? 1,
      config.distance ?? 0,
      config.angle ?? Math.PI / 3,
      config.penumbra ?? 0,
      config.decay ?? 2
    );

    if (config.position) {
      light.position.copy(config.position);
    }

    if (config.target) {
      light.target.position.copy(config.target);
      this.scene.add(light.target);
    }

    if (config.castShadow) {
      light.castShadow = true;
      light.shadow.mapSize.width = 1024;
      light.shadow.mapSize.height = 1024;
      light.shadow.camera.near = 0.5;
      light.shadow.camera.far = 500;
    }

    this.lights.set(id, light);
    this.scene.add(light);

    return light;
  }

  addHemisphereLight(
    id: string,
    skyColor: number | string = 0x87ceeb,
    groundColor: number | string = 0x654321,
    intensity: number = 1
  ): THREE.HemisphereLight {
    const light = new THREE.HemisphereLight(skyColor, groundColor, intensity);

    this.lights.set(id, light);
    this.scene.add(light);

    return light;
  }

  getLight(id: string): THREE.Light | undefined {
    return this.lights.get(id);
  }

  removeLight(id: string): void {
    const light = this.lights.get(id);
    if (light) {
      this.scene.remove(light);
      this.lights.delete(id);
      light.dispose();
    }
  }

  setLightIntensity(id: string, intensity: number): void {
    const light = this.lights.get(id);
    if (light) {
      light.intensity = intensity;
    }
  }

  setLightColor(id: string, color: number | string): void {
    const light = this.lights.get(id);
    if (light) {
      light.color.set(color);
    }
  }

  dispose(): void {
    this.lights.forEach((light) => {
      this.scene.remove(light);
      light.dispose();
    });
    this.lights.clear();
  }
}
```

### 2. Day/Night Cycle

```typescript
// lights/DayNightCycle.ts
import * as THREE from 'three';

export interface TimeOfDay {
  hour: number; // 0-24
  sunColor: THREE.Color;
  skyColor: THREE.Color;
  groundColor: THREE.Color;
  ambientIntensity: number;
  sunIntensity: number;
  sunPosition: THREE.Vector3;
}

export class DayNightCycle {
  private currentTime = 12; // Noon
  private timeSpeed = 1; // Hours per second
  private cycleLength = 24; // Hours

  private sunLight: THREE.DirectionalLight;
  private hemisphereLight: THREE.HemisphereLight;
  private ambientLight: THREE.AmbientLight;

  private readonly timeSteps: TimeOfDay[] = [
    // Midnight
    {
      hour: 0,
      sunColor: new THREE.Color(0x0c1445),
      skyColor: new THREE.Color(0x0a0a1e),
      groundColor: new THREE.Color(0x050508),
      ambientIntensity: 0.1,
      sunIntensity: 0,
      sunPosition: new THREE.Vector3(0, -1, 0),
    },
    // Dawn
    {
      hour: 6,
      sunColor: new THREE.Color(0xff6347),
      skyColor: new THREE.Color(0xff7f50),
      groundColor: new THREE.Color(0x2f1810),
      ambientIntensity: 0.3,
      sunIntensity: 0.5,
      sunPosition: new THREE.Vector3(1, 0, 0),
    },
    // Noon
    {
      hour: 12,
      sunColor: new THREE.Color(0xfffaf0),
      skyColor: new THREE.Color(0x87ceeb),
      groundColor: new THREE.Color(0x654321),
      ambientIntensity: 0.5,
      sunIntensity: 1,
      sunPosition: new THREE.Vector3(0, 1, 0),
    },
    // Dusk
    {
      hour: 18,
      sunColor: new THREE.Color(0xff4500),
      skyColor: new THREE.Color(0xff6347),
      groundColor: new THREE.Color(0x1a0f08),
      ambientIntensity: 0.3,
      sunIntensity: 0.5,
      sunPosition: new THREE.Vector3(-1, 0, 0),
    },
    // Midnight (wrap)
    {
      hour: 24,
      sunColor: new THREE.Color(0x0c1445),
      skyColor: new THREE.Color(0x0a0a1e),
      groundColor: new THREE.Color(0x050508),
      ambientIntensity: 0.1,
      sunIntensity: 0,
      sunPosition: new THREE.Vector3(0, -1, 0),
    },
  ];

  constructor(
    sunLight: THREE.DirectionalLight,
    hemisphereLight: THREE.HemisphereLight,
    ambientLight: THREE.AmbientLight
  ) {
    this.sunLight = sunLight;
    this.hemisphereLight = hemisphereLight;
    this.ambientLight = ambientLight;
  }

  update(deltaTime: number): void {
    this.currentTime += this.timeSpeed * deltaTime;

    if (this.currentTime >= this.cycleLength) {
      this.currentTime = 0;
    }

    this.applyTimeOfDay(this.currentTime);
  }

  private applyTimeOfDay(hour: number): void {
    // Find surrounding time steps
    let prevStep = this.timeSteps[0];
    let nextStep = this.timeSteps[1];

    for (let i = 0; i < this.timeSteps.length - 1; i++) {
      if (hour >= this.timeSteps[i].hour && hour < this.timeSteps[i + 1].hour) {
        prevStep = this.timeSteps[i];
        nextStep = this.timeSteps[i + 1];
        break;
      }
    }

    // Interpolate
    const duration = nextStep.hour - prevStep.hour;
    const elapsed = hour - prevStep.hour;
    const t = elapsed / duration;

    // Colors
    this.sunLight.color.lerpColors(prevStep.sunColor, nextStep.sunColor, t);
    this.hemisphereLight.color.lerpColors(prevStep.skyColor, nextStep.skyColor, t);
    this.hemisphereLight.groundColor.lerpColors(
      prevStep.groundColor,
      nextStep.groundColor,
      t
    );

    // Intensities
    this.ambientLight.intensity = THREE.MathUtils.lerp(
      prevStep.ambientIntensity,
      nextStep.ambientIntensity,
      t
    );
    this.sunLight.intensity = THREE.MathUtils.lerp(
      prevStep.sunIntensity,
      nextStep.sunIntensity,
      t
    );

    // Position
    this.sunLight.position.lerpVectors(prevStep.sunPosition, nextStep.sunPosition, t);
    this.sunLight.position.multiplyScalar(50);
  }

  setTime(hour: number): void {
    this.currentTime = hour % this.cycleLength;
  }

  setTimeSpeed(speed: number): void {
    this.timeSpeed = speed;
  }

  getCurrentTime(): number {
    return this.currentTime;
  }
}
```

### 3. Light Probe System

```typescript
// lights/LightProbeSystem.ts
import * as THREE from 'three';

export class LightProbeSystem {
  private scene: THREE.Scene;
  private lightProbe: THREE.LightProbe;

  constructor(scene: THREE.Scene) {
    this.scene = scene;
    this.lightProbe = new THREE.LightProbe();
    this.scene.add(this.lightProbe);
  }

  async fromCubeRenderTarget(cubeRenderTarget: THREE.WebGLCubeRenderTarget): Promise<void> {
    const generator = new THREE.PMREMGenerator(cubeRenderTarget.texture.source.data);
    const cubeUV = generator.fromCubemap(cubeRenderTarget.texture);

    this.lightProbe.copy(THREE.LightProbeGenerator.fromCubeRenderTarget(cubeRenderTarget));

    generator.dispose();
  }

  async fromEquirectangular(texture: THREE.Texture, renderer: THREE.WebGLRenderer): Promise<void> {
    const generator = new THREE.PMREMGenerator(renderer);
    const renderTarget = generator.fromEquirectangular(texture);

    this.lightProbe.copy(THREE.LightProbeGenerator.fromCubeRenderTarget(renderTarget));

    generator.dispose();
    renderTarget.dispose();
  }

  setIntensity(intensity: number): void {
    this.lightProbe.intensity = intensity;
  }

  dispose(): void {
    this.scene.remove(this.lightProbe);
  }
}
```

### 4. Dynamic Light Pool

```typescript
// lights/DynamicLightPool.ts
import * as THREE from 'three';

export class DynamicLightPool {
  private scene: THREE.Scene;
  private availableLights: THREE.PointLight[] = [];
  private activeLights = new Map<string, THREE.PointLight>();
  private maxLights: number;

  constructor(scene: THREE.Scene, maxLights: number = 8) {
    this.scene = scene;
    this.maxLights = maxLights;

    // Pre-create lights
    for (let i = 0; i < maxLights; i++) {
      const light = new THREE.PointLight(0xffffff, 0, 10, 2);
      light.visible = false;
      this.scene.add(light);
      this.availableLights.push(light);
    }
  }

  requestLight(
    id: string,
    position: THREE.Vector3,
    color: number | string,
    intensity: number,
    distance: number = 10
  ): THREE.PointLight | null {
    // If light already active, update it
    if (this.activeLights.has(id)) {
      const light = this.activeLights.get(id)!;
      light.position.copy(position);
      light.color.set(color);
      light.intensity = intensity;
      light.distance = distance;
      return light;
    }

    // Get available light
    const light = this.availableLights.pop();
    if (!light) {
      console.warn('No available lights in pool');
      return null;
    }

    // Configure light
    light.position.copy(position);
    light.color.set(color);
    light.intensity = intensity;
    light.distance = distance;
    light.visible = true;

    this.activeLights.set(id, light);

    return light;
  }

  releaseLight(id: string): void {
    const light = this.activeLights.get(id);
    if (light) {
      light.visible = false;
      light.intensity = 0;
      this.activeLights.delete(id);
      this.availableLights.push(light);
    }
  }

  updateLight(id: string, position: THREE.Vector3, intensity?: number): void {
    const light = this.activeLights.get(id);
    if (light) {
      light.position.copy(position);
      if (intensity !== undefined) {
        light.intensity = intensity;
      }
    }
  }

  dispose(): void {
    this.activeLights.forEach((light) => {
      this.scene.remove(light);
      light.dispose();
    });
    this.availableLights.forEach((light) => {
      this.scene.remove(light);
      light.dispose();
    });
    this.activeLights.clear();
    this.availableLights = [];
  }
}
```

## Usage Examples

```typescript
// Example 1: Basic three-point lighting
import { LightManager } from './lights/LightManager';

const lightManager = new LightManager(scene);

// Key light (main light)
lightManager.addDirectionalLight('key', {
  color: 0xffffff,
  intensity: 1,
  position: new THREE.Vector3(5, 10, 5),
  castShadow: true,
});

// Fill light (soften shadows)
lightManager.addDirectionalLight('fill', {
  color: 0x8888ff,
  intensity: 0.4,
  position: new THREE.Vector3(-5, 5, 5),
});

// Back light (rim light)
lightManager.addDirectionalLight('back', {
  color: 0xffffff,
  intensity: 0.3,
  position: new THREE.Vector3(0, 5, -10),
});

// Ambient
lightManager.addAmbientLight('ambient', {
  color: 0x404040,
  intensity: 0.2,
});

// Example 2: Day/night cycle
import { DayNightCycle } from './lights/DayNightCycle';

const sunLight = lightManager.getLight('sun') as THREE.DirectionalLight;
const hemiLight = lightManager.getLight('hemi') as THREE.HemisphereLight;
const ambientLight = lightManager.getLight('ambient') as THREE.AmbientLight;

const dayNight = new DayNightCycle(sunLight, hemiLight, ambientLight);
dayNight.setTime(12); // Start at noon
dayNight.setTimeSpeed(0.1); // 0.1 hours per second

function animate() {
  dayNight.update(deltaTime);
  renderer.render(scene, camera);
}

// Example 3: Dynamic light pool
import { DynamicLightPool } from './lights/DynamicLightPool';

const lightPool = new DynamicLightPool(scene, 8);

// Spawn light
lightPool.requestLight(
  'torch_1',
  new THREE.Vector3(5, 2, 5),
  0xff6600,
  2,
  10
);

// Update light position
lightPool.updateLight('torch_1', playerPosition);

// Remove light
lightPool.releaseLight('torch_1');
```

## Checklist

- [ ] Set up ambient light for base illumination
- [ ] Add directional light for sun/moon
- [ ] Configure shadow casting for main lights
- [ ] Add point lights for localized lighting
- [ ] Implement hemisphere light for outdoor scenes
- [ ] Limit total active lights (< 8 for mobile)
- [ ] Use light pools for dynamic lights
- [ ] Bake static lighting when possible
- [ ] Test lighting on target devices
- [ ] Optimize shadow map sizes
- [ ] Use realistic color temperatures
- [ ] Profile light performance

## Common Pitfalls

1. **Too many lights**: Performance drops rapidly
2. **No ambient light**: Pure black shadows
3. **Wrong color temperatures**: Unrealistic look
4. **High shadow map sizes**: Memory/performance issues
5. **Not limiting light distance**: Affects unnecessary objects
6. **Forgetting to dispose**: Memory leaks
7. **Static lights in update loop**: Wasted CPU

## Performance Tips

- Limit total lights to 4-8 (mobile) or 8-16 (desktop)
- Use ambient/hemisphere for fill instead of multiple lights
- Bake static lighting into lightmaps
- Use light pools for dynamic lights
- Disable shadows on distant lights
- Use lower shadow map sizes for point lights (512-1024)
- Use directional lights for sun (one shadow map vs 6 for point)
- Turn off lights that are out of view
- Use hemisphere light instead of ambient + directional

## Related Skills

- `threejs-scene-setup` - Scene initialization
- `threejs-shadows` - Shadow configuration
- `threejs-material-systems` - Material lighting response
- `mobile-performance` - Mobile optimization


## Skill: `threejs-loaders`
*Source: GameStudio-main*

# Three.js Loaders

## Quick Start

```javascript
import * as THREE from "three";
import { GLTFLoader } from "three/addons/loaders/GLTFLoader.js";

// Load GLTF model
const loader = new GLTFLoader();
loader.load("model.glb", (gltf) => {
  scene.add(gltf.scene);
});

// Load texture
const textureLoader = new THREE.TextureLoader();
const texture = textureLoader.load("texture.jpg");
```

## LoadingManager

Coordinate multiple loaders and track progress.

```javascript
const manager = new THREE.LoadingManager();

// Callbacks
manager.onStart = (url, loaded, total) => {
  console.log(`Started loading: ${url}`);
};

manager.onLoad = () => {
  console.log("All assets loaded!");
  startGame();
};

manager.onProgress = (url, loaded, total) => {
  const progress = (loaded / total) * 100;
  console.log(`Loading: ${progress.toFixed(1)}%`);
  updateProgressBar(progress);
};

manager.onError = (url) => {
  console.error(`Error loading: ${url}`);
};

// Use manager with loaders
const textureLoader = new THREE.TextureLoader(manager);
const gltfLoader = new GLTFLoader(manager);

// Load assets
textureLoader.load("texture1.jpg");
textureLoader.load("texture2.jpg");
gltfLoader.load("model.glb");
// onLoad fires when ALL are complete
```

## Texture Loading

### TextureLoader

```javascript
const loader = new THREE.TextureLoader();

// Callback style
loader.load(
  "texture.jpg",
  (texture) => {
    // onLoad
    material.map = texture;
    material.needsUpdate = true;
  },
  undefined, // onProgress - not supported for image loading
  (error) => {
    // onError
    console.error("Error loading texture", error);
  },
);

// Synchronous (returns texture, loads async)
const texture = loader.load("texture.jpg");
material.map = texture;
```

### Texture Configuration

```javascript
const texture = loader.load("texture.jpg", (tex) => {
  // Color space (important for color accuracy)
  tex.colorSpace = THREE.SRGBColorSpace; // For color/albedo maps
  // tex.colorSpace = THREE.LinearSRGBColorSpace;  // For data maps (normal, roughness)

  // Wrapping
  tex.wrapS = THREE.RepeatWrapping;
  tex.wrapT = THREE.RepeatWrapping;
  // ClampToEdgeWrapping, RepeatWrapping, MirroredRepeatWrapping

  // Repeat/offset
  tex.repeat.set(2, 2);
  tex.offset.set(0.5, 0.5);
  tex.rotation = Math.PI / 4;
  tex.center.set(0.5, 0.5);

  // Filtering
  tex.minFilter = THREE.LinearMipmapLinearFilter; // Default
  tex.magFilter = THREE.LinearFilter; // Default
  // NearestFilter - pixelated
  // LinearFilter - smooth
  // LinearMipmapLinearFilter - smooth with mipmaps

  // Anisotropic filtering (sharper at angles)
  tex.anisotropy = renderer.capabilities.getMaxAnisotropy();

  // Flip Y (usually true for standard textures)
  tex.flipY = true;

  tex.needsUpdate = true;
});
```

### CubeTextureLoader

For environment maps and skyboxes.

```javascript
const loader = new THREE.CubeTextureLoader();

// Load 6 faces
const cubeTexture = loader.load([
  "px.jpg",
  "nx.jpg", // positive/negative X
  "py.jpg",
  "ny.jpg", // positive/negative Y
  "pz.jpg",
  "nz.jpg", // positive/negative Z
]);

// Use as background
scene.background = cubeTexture;

// Use as environment map
scene.environment = cubeTexture;
material.envMap = cubeTexture;
```

### HDR/EXR Loading

```javascript
import { RGBELoader } from "three/addons/loaders/RGBELoader.js";
import { EXRLoader } from "three/addons/loaders/EXRLoader.js";

// HDR
const rgbeLoader = new RGBELoader();
rgbeLoader.load("environment.hdr", (texture) => {
  texture.mapping = THREE.EquirectangularReflectionMapping;
  scene.environment = texture;
  scene.background = texture;
});

// EXR
const exrLoader = new EXRLoader();
exrLoader.load("environment.exr", (texture) => {
  texture.mapping = THREE.EquirectangularReflectionMapping;
  scene.environment = texture;
});
```

### PMREMGenerator

Generate prefiltered environment maps for PBR.

```javascript
import { RGBELoader } from "three/addons/loaders/RGBELoader.js";

const pmremGenerator = new THREE.PMREMGenerator(renderer);
pmremGenerator.compileEquirectangularShader();

new RGBELoader().load("environment.hdr", (texture) => {
  const envMap = pmremGenerator.fromEquirectangular(texture).texture;

  scene.environment = envMap;
  scene.background = envMap;

  texture.dispose();
  pmremGenerator.dispose();
});
```

## GLTF/GLB Loading

The most common 3D format for web.

```javascript
import { GLTFLoader } from "three/addons/loaders/GLTFLoader.js";

const loader = new GLTFLoader();

loader.load("model.glb", (gltf) => {
  // The loaded scene
  const model = gltf.scene;
  scene.add(model);

  // Animations
  const animations = gltf.animations;
  if (animations.length > 0) {
    const mixer = new THREE.AnimationMixer(model);
    animations.forEach((clip) => {
      mixer.clipAction(clip).play();
    });
  }

  // Cameras (if any)
  const cameras = gltf.cameras;

  // Asset info
  console.log(gltf.asset); // Version, generator, etc.

  // User data from Blender/etc
  console.log(gltf.userData);
});
```

### GLTF with Draco Compression

```javascript
import { GLTFLoader } from "three/addons/loaders/GLTFLoader.js";
import { DRACOLoader } from "three/addons/loaders/DRACOLoader.js";

const dracoLoader = new DRACOLoader();
dracoLoader.setDecoderPath(
  "https://www.gstatic.com/draco/versioned/decoders/1.5.6/",
);
dracoLoader.preload();

const gltfLoader = new GLTFLoader();
gltfLoader.setDRACOLoader(dracoLoader);

gltfLoader.load("compressed-model.glb", (gltf) => {
  scene.add(gltf.scene);
});
```

### GLTF with KTX2 Textures

```javascript
import { GLTFLoader } from "three/addons/loaders/GLTFLoader.js";
import { KTX2Loader } from "three/addons/loaders/KTX2Loader.js";

const ktx2Loader = new KTX2Loader();
ktx2Loader.setTranscoderPath(
  "https://cdn.jsdelivr.net/npm/three@0.160.0/examples/jsm/libs/basis/",
);
ktx2Loader.detectSupport(renderer);

const gltfLoader = new GLTFLoader();
gltfLoader.setKTX2Loader(ktx2Loader);

gltfLoader.load("model-with-ktx2.glb", (gltf) => {
  scene.add(gltf.scene);
});
```

### Process GLTF Content

```javascript
loader.load("model.glb", (gltf) => {
  const model = gltf.scene;

  // Enable shadows
  model.traverse((child) => {
    if (child.isMesh) {
      child.castShadow = true;
      child.receiveShadow = true;
    }
  });

  // Find specific mesh
  const head = model.getObjectByName("Head");

  // Adjust materials
  model.traverse((child) => {
    if (child.isMesh && child.material) {
      child.material.envMapIntensity = 0.5;
    }
  });

  // Center and scale
  const box = new THREE.Box3().setFromObject(model);
  const center = box.getCenter(new THREE.Vector3());
  const size = box.getSize(new THREE.Vector3());

  model.position.sub(center);
  const maxDim = Math.max(size.x, size.y, size.z);
  model.scale.setScalar(1 / maxDim);

  scene.add(model);
});
```

## Other Model Formats

### OBJ + MTL

```javascript
import { OBJLoader } from "three/addons/loaders/OBJLoader.js";
import { MTLLoader } from "three/addons/loaders/MTLLoader.js";

const mtlLoader = new MTLLoader();
mtlLoader.load("model.mtl", (materials) => {
  materials.preload();

  const objLoader = new OBJLoader();
  objLoader.setMaterials(materials);
  objLoader.load("model.obj", (object) => {
    scene.add(object);
  });
});
```

### FBX

```javascript
import { FBXLoader } from "three/addons/loaders/FBXLoader.js";

const loader = new FBXLoader();
loader.load("model.fbx", (object) => {
  // FBX often has large scale
  object.scale.setScalar(0.01);

  // Animations
  const mixer = new THREE.AnimationMixer(object);
  object.animations.forEach((clip) => {
    mixer.clipAction(clip).play();
  });

  scene.add(object);
});
```

### STL

```javascript
import { STLLoader } from "three/addons/loaders/STLLoader.js";

const loader = new STLLoader();
loader.load("model.stl", (geometry) => {
  const material = new THREE.MeshStandardMaterial({ color: 0x888888 });
  const mesh = new THREE.Mesh(geometry, material);
  scene.add(mesh);
});
```

### PLY

```javascript
import { PLYLoader } from "three/addons/loaders/PLYLoader.js";

const loader = new PLYLoader();
loader.load("model.ply", (geometry) => {
  geometry.computeVertexNormals();
  const material = new THREE.MeshStandardMaterial({ vertexColors: true });
  const mesh = new THREE.Mesh(geometry, material);
  scene.add(mesh);
});
```

## Async/Promise Loading

### Promisified Loader

```javascript
function loadModel(url) {
  return new Promise((resolve, reject) => {
    loader.load(url, resolve, undefined, reject);
  });
}

// Usage
async function init() {
  try {
    const gltf = await loadModel("model.glb");
    scene.add(gltf.scene);
  } catch (error) {
    console.error("Failed to load model:", error);
  }
}
```

### Load Multiple Assets

```javascript
async function loadAssets() {
  const [modelGltf, envTexture, colorTexture] = await Promise.all([
    loadGLTF("model.glb"),
    loadRGBE("environment.hdr"),
    loadTexture("color.jpg"),
  ]);

  scene.add(modelGltf.scene);
  scene.environment = envTexture;
  material.map = colorTexture;
}

// Helper functions
function loadGLTF(url) {
  return new Promise((resolve, reject) => {
    new GLTFLoader().load(url, resolve, undefined, reject);
  });
}

function loadRGBE(url) {
  return new Promise((resolve, reject) => {
    new RGBELoader().load(
      url,
      (texture) => {
        texture.mapping = THREE.EquirectangularReflectionMapping;
        resolve(texture);
      },
      undefined,
      reject,
    );
  });
}

function loadTexture(url) {
  return new Promise((resolve, reject) => {
    new THREE.TextureLoader().load(url, resolve, undefined, reject);
  });
}
```

## Caching

### Built-in Cache

```javascript
// Enable cache
THREE.Cache.enabled = true;

// Clear cache
THREE.Cache.clear();

// Manual cache management
THREE.Cache.add("key", data);
THREE.Cache.get("key");
THREE.Cache.remove("key");
```

### Custom Asset Manager

```javascript
class AssetManager {
  constructor() {
    this.textures = new Map();
    this.models = new Map();
    this.gltfLoader = new GLTFLoader();
    this.textureLoader = new THREE.TextureLoader();
  }

  async loadTexture(key, url) {
    if (this.textures.has(key)) {
      return this.textures.get(key);
    }

    const texture = await new Promise((resolve, reject) => {
      this.textureLoader.load(url, resolve, undefined, reject);
    });

    this.textures.set(key, texture);
    return texture;
  }

  async loadModel(key, url) {
    if (this.models.has(key)) {
      return this.models.get(key).clone();
    }

    const gltf = await new Promise((resolve, reject) => {
      this.gltfLoader.load(url, resolve, undefined, reject);
    });

    this.models.set(key, gltf.scene);
    return gltf.scene.clone();
  }

  dispose() {
    this.textures.forEach((t) => t.dispose());
    this.textures.clear();
    this.models.clear();
  }
}

// Usage
const assets = new AssetManager();
const texture = await assets.loadTexture("brick", "brick.jpg");
const model = await assets.loadModel("tree", "tree.glb");
```

## Loading from Different Sources

### Data URL / Base64

```javascript
const loader = new THREE.TextureLoader();
const texture = loader.load("data:image/png;base64,iVBORw0KGgo...");
```

### Blob URL

```javascript
async function loadFromBlob(blob) {
  const url = URL.createObjectURL(blob);
  const texture = await loadTexture(url);
  URL.revokeObjectURL(url);
  return texture;
}
```

### ArrayBuffer

```javascript
// From fetch
const response = await fetch("model.glb");
const buffer = await response.arrayBuffer();

// Parse with loader
const loader = new GLTFLoader();
loader.parse(buffer, "", (gltf) => {
  scene.add(gltf.scene);
});
```

### Custom Path/URL

```javascript
// Set base path
loader.setPath("assets/models/");
loader.load("model.glb"); // Loads from assets/models/model.glb

// Set resource path (for textures referenced in model)
loader.setResourcePath("assets/textures/");

// Custom URL modifier
manager.setURLModifier((url) => {
  return `https://cdn.example.com/${url}`;
});
```

## Error Handling

```javascript
// Graceful fallback
async function loadWithFallback(primaryUrl, fallbackUrl) {
  try {
    return await loadModel(primaryUrl);
  } catch (error) {
    console.warn(`Primary failed, trying fallback: ${error}`);
    return await loadModel(fallbackUrl);
  }
}

// Retry logic
async function loadWithRetry(url, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await loadModel(url);
    } catch (error) {
      if (i === maxRetries - 1) throw error;
      await new Promise((r) => setTimeout(r, 1000 * (i + 1)));
    }
  }
}

// Timeout
async function loadWithTimeout(url, timeout = 30000) {
  const controller = new AbortController();
  const timeoutId = setTimeout(() => controller.abort(), timeout);

  try {
    const response = await fetch(url, { signal: controller.signal });
    clearTimeout(timeoutId);
    return response;
  } catch (error) {
    if (error.name === "AbortError") {
      throw new Error("Loading timed out");
    }
    throw error;
  }
}
```

## Performance Tips

1. **Use compressed formats**: DRACO for geometry, KTX2/Basis for textures
2. **Load progressively**: Show placeholders while loading
3. **Lazy load**: Only load what's needed
4. **Use CDN**: Faster asset delivery
5. **Enable cache**: `THREE.Cache.enabled = true`

```javascript
// Progressive loading with placeholder
const placeholder = new THREE.Mesh(
  new THREE.BoxGeometry(1, 1, 1),
  new THREE.MeshBasicMaterial({ wireframe: true }),
);
scene.add(placeholder);

loadModel("model.glb").then((gltf) => {
  scene.remove(placeholder);
  scene.add(gltf.scene);
});
```

## See Also

- `threejs-texture-management` - Texture configuration
- `threejs-animation` - Playing loaded animations
- `threejs-material-systems` - Material from loaded models


## Skill: `threejs-material-systems`
*Source: GameStudio-main*

# Three.js Material Systems

## When to Use

Use this skill when:
- Setting up materials for 3D objects
- Optimizing material performance on mobile
- Creating custom shader materials
- Managing material memory and reuse
- Implementing PBR workflows

## Core Principles

1. **Material Reuse**: Share materials across meshes to reduce draw calls
2. **Mobile-First Materials**: Use simpler materials (MeshLambert/MeshPhong) on mobile
3. **Texture Efficiency**: Minimize texture count and use atlases
4. **Shader Optimization**: Write efficient shaders, avoid branching
5. **Proper Disposal**: Dispose materials and textures to prevent leaks
6. **Parameter Updates**: Use `material.needsUpdate` sparingly

## Implementation

### 1. Material Manager

```typescript
import * as THREE from 'three';

export interface MaterialConfig {
  type: 'basic' | 'lambert' | 'phong' | 'standard' | 'physical' | 'toon';
  color?: number;
  map?: THREE.Texture;
  normalMap?: THREE.Texture;
  roughness?: number;
  metalness?: number;
  transparent?: boolean;
  opacity?: number;
}

export class MaterialManager {
  private materials = new Map<string, THREE.Material>();
  private sharedMaterials = new Map<string, THREE.Material>();

  /**
   * Create or get cached material
   */
  getMaterial(id: string, config: MaterialConfig): THREE.Material {
    if (this.materials.has(id)) {
      return this.materials.get(id)!;
    }

    const material = this.createMaterial(config);
    this.materials.set(id, material);
    return material;
  }

  /**
   * Create material based on config
   */
  private createMaterial(config: MaterialConfig): THREE.Material {
    const baseProps = {
      color: config.color ?? 0xffffff,
      map: config.map,
      transparent: config.transparent,
      opacity: config.opacity,
    };

    switch (config.type) {
      case 'basic':
        return new THREE.MeshBasicMaterial(baseProps);

      case 'lambert':
        return new THREE.MeshLambertMaterial(baseProps);

      case 'phong':
        return new THREE.MeshPhongMaterial({
          ...baseProps,
          normalMap: config.normalMap,
        });

      case 'standard':
        return new THREE.MeshStandardMaterial({
          ...baseProps,
          normalMap: config.normalMap,
          roughness: config.roughness ?? 0.5,
          metalness: config.metalness ?? 0.5,
        });

      case 'physical':
        return new THREE.MeshPhysicalMaterial({
          ...baseProps,
          normalMap: config.normalMap,
          roughness: config.roughness ?? 0.5,
          metalness: config.metalness ?? 0.5,
        });

      case 'toon':
        return new THREE.MeshToonMaterial(baseProps);

      default:
        return new THREE.MeshStandardMaterial(baseProps);
    }
  }

  /**
   * Clone material for unique instances
   */
  cloneMaterial(id: string): THREE.Material | undefined {
    const original = this.materials.get(id);
    if (!original) return undefined;

    return original.clone();
  }

  /**
   * Update material properties
   */
  updateMaterial(id: string, updates: Partial<MaterialConfig>): void {
    const material = this.materials.get(id);
    if (!material) return;

    Object.assign(material, updates);
    material.needsUpdate = true;
  }

  /**
   * Dispose material and remove from cache
   */
  dispose(id: string): void {
    const material = this.materials.get(id);
    if (material) {
      material.dispose();
      this.materials.delete(id);
    }
  }

  /**
   * Dispose all materials
   */
  disposeAll(): void {
    this.materials.forEach(material => material.dispose());
    this.materials.clear();
  }
}
```

### 2. Standard Materials

```typescript
export class StandardMaterials {
  /**
   * Create PBR material
   */
  static createPBR(options: {
    color?: number;
    roughness?: number;
    metalness?: number;
    map?: THREE.Texture;
    normalMap?: THREE.Texture;
    roughnessMap?: THREE.Texture;
    metalnessMap?: THREE.Texture;
    aoMap?: THREE.Texture;
    envMap?: THREE.Texture;
  }): THREE.MeshStandardMaterial {
    return new THREE.MeshStandardMaterial({
      color: options.color ?? 0xffffff,
      roughness: options.roughness ?? 0.5,
      metalness: options.metalness ?? 0.0,
      map: options.map,
      normalMap: options.normalMap,
      roughnessMap: options.roughnessMap,
      metalnessMap: options.metalnessMap,
      aoMap: options.aoMap,
      envMap: options.envMap,
    });
  }

  /**
   * Create mobile-optimized material (Lambert for performance)
   */
  static createMobile(color: number, map?: THREE.Texture): THREE.MeshLambertMaterial {
    return new THREE.MeshLambertMaterial({
      color,
      map,
    });
  }

  /**
   * Create transparent material
   */
  static createTransparent(
    color: number,
    opacity: number
  ): THREE.MeshStandardMaterial {
    return new THREE.MeshStandardMaterial({
      color,
      transparent: true,
      opacity,
      depthWrite: false, // Important for proper transparency sorting
    });
  }

  /**
   * Create toon shading material
   */
  static createToon(
    color: number,
    gradientMap?: THREE.Texture
  ): THREE.MeshToonMaterial {
    return new THREE.MeshToonMaterial({
      color,
      gradientMap,
    });
  }

  /**
   * Create emissive glowing material
   */
  static createEmissive(
    color: number,
    emissiveColor: number,
    emissiveIntensity: number
  ): THREE.MeshStandardMaterial {
    return new THREE.MeshStandardMaterial({
      color,
      emissive: emissiveColor,
      emissiveIntensity,
    });
  }
}
```

### 3. Custom Shader Materials

```typescript
export class CustomShaderMaterials {
  /**
   * Create basic custom shader material
   */
  static createCustom(
    vertexShader: string,
    fragmentShader: string,
    uniforms: { [key: string]: THREE.IUniform }
  ): THREE.ShaderMaterial {
    return new THREE.ShaderMaterial({
      vertexShader,
      fragmentShader,
      uniforms,
    });
  }

  /**
   * Create animated water shader
   */
  static createWater(): THREE.ShaderMaterial {
    const uniforms = {
      time: { value: 0.0 },
      color: { value: new THREE.Color(0x0077be) },
      opacity: { value: 0.8 },
    };

    const vertexShader = `
      uniform float time;
      varying vec2 vUv;
      varying vec3 vPosition;

      void main() {
        vUv = uv;
        vPosition = position;

        vec3 pos = position;
        pos.z += sin(pos.x * 2.0 + time) * 0.1;
        pos.z += cos(pos.y * 2.0 + time) * 0.1;

        gl_Position = projectionMatrix * modelViewMatrix * vec4(pos, 1.0);
      }
    `;

    const fragmentShader = `
      uniform vec3 color;
      uniform float opacity;
      varying vec2 vUv;

      void main() {
        gl_FragColor = vec4(color, opacity);
      }
    `;

    return new THREE.ShaderMaterial({
      uniforms,
      vertexShader,
      fragmentShader,
      transparent: true,
    });
  }

  /**
   * Create vertex color shader
   */
  static createVertexColor(): THREE.ShaderMaterial {
    const vertexShader = `
      attribute vec3 color;
      varying vec3 vColor;

      void main() {
        vColor = color;
        gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
      }
    `;

    const fragmentShader = `
      varying vec3 vColor;

      void main() {
        gl_FragColor = vec4(vColor, 1.0);
      }
    `;

    return new THREE.ShaderMaterial({
      vertexShader,
      fragmentShader,
      vertexColors: true,
    });
  }

  /**
   * Create dissolve effect shader
   */
  static createDissolve(): THREE.ShaderMaterial {
    const uniforms = {
      progress: { value: 0.0 },
      color: { value: new THREE.Color(0xff6600) },
      map: { value: null },
    };

    const vertexShader = `
      varying vec2 vUv;

      void main() {
        vUv = uv;
        gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
      }
    `;

    const fragmentShader = `
      uniform float progress;
      uniform vec3 color;
      uniform sampler2D map;
      varying vec2 vUv;

      void main() {
        vec4 texColor = texture2D(map, vUv);
        float noise = fract(sin(dot(vUv, vec2(12.9898, 78.233))) * 43758.5453);

        if (noise > progress) {
          gl_FragColor = texColor;
        } else {
          // Dissolve edge glow
          float edge = smoothstep(progress - 0.1, progress, noise);
          gl_FragColor = vec4(color * edge, edge);
        }
      }
    `;

    return new THREE.ShaderMaterial({
      uniforms,
      vertexShader,
      fragmentShader,
      transparent: true,
    });
  }
}
```

### 4. Material Instances and Variants

```typescript
export class MaterialInstanceManager {
  private baseMaterial: THREE.Material;
  private instances = new Map<string, THREE.Material>();

  constructor(baseMaterial: THREE.Material) {
    this.baseMaterial = baseMaterial;
  }

  /**
   * Create material instance with overrides
   */
  createInstance(
    id: string,
    overrides: Partial<THREE.MaterialParameters>
  ): THREE.Material {
    const instance = this.baseMaterial.clone();
    Object.assign(instance, overrides);

    this.instances.set(id, instance);
    return instance;
  }

  /**
   * Get or create instance
   */
  getInstance(
    id: string,
    overrides?: Partial<THREE.MaterialParameters>
  ): THREE.Material {
    if (this.instances.has(id)) {
      return this.instances.get(id)!;
    }

    return overrides ? this.createInstance(id, overrides) : this.baseMaterial;
  }

  /**
   * Update all instances
   */
  updateAll(updates: Partial<THREE.MaterialParameters>): void {
    Object.assign(this.baseMaterial, updates);
    this.baseMaterial.needsUpdate = true;

    this.instances.forEach(instance => {
      Object.assign(instance, updates);
      instance.needsUpdate = true;
    });
  }

  /**
   * Dispose all instances
   */
  dispose(): void {
    this.instances.forEach(instance => instance.dispose());
    this.instances.clear();
    this.baseMaterial.dispose();
  }
}
```

### 5. Material Pooling

```typescript
export class MaterialPool<T extends THREE.Material> {
  private available: T[] = [];
  private inUse = new Set<T>();

  constructor(
    private factory: () => T,
    initialSize: number = 10
  ) {
    for (let i = 0; i < initialSize; i++) {
      this.available.push(this.factory());
    }
  }

  acquire(): T {
    let material = this.available.pop();

    if (!material) {
      material = this.factory();
    }

    this.inUse.add(material);
    return material;
  }

  release(material: T): void {
    if (this.inUse.has(material)) {
      this.inUse.delete(material);
      this.available.push(material);
    }
  }

  dispose(): void {
    this.available.forEach(m => m.dispose());
    this.inUse.forEach(m => m.dispose());
    this.available = [];
    this.inUse.clear();
  }
}
```

## Usage Examples

```typescript
// Material manager
const materialManager = new MaterialManager();

const playerMaterial = materialManager.getMaterial('player', {
  type: 'standard',
  color: 0x00ff00,
  roughness: 0.7,
  metalness: 0.3,
});

// Custom shader with animation
const waterMaterial = CustomShaderMaterials.createWater();

// Update in render loop
function animate(time: number) {
  waterMaterial.uniforms.time.value = time * 0.001;
}

// Material pooling
const materialPool = new MaterialPool(
  () => new THREE.MeshStandardMaterial({ color: 0xff0000 }),
  20
);

const mat1 = materialPool.acquire();
// ... use material ...
materialPool.release(mat1);

// Cleanup
materialManager.disposeAll();
materialPool.dispose();
```

## Checklist

- [ ] Reuse materials across multiple meshes
- [ ] Use simpler materials on mobile (Lambert/Phong)
- [ ] Dispose materials when no longer needed
- [ ] Pool materials for frequently created objects
- [ ] Use texture atlases to reduce material count
- [ ] Minimize use of transparent materials
- [ ] Set depthWrite=false for transparent objects
- [ ] Avoid material.needsUpdate in render loop
- [ ] Use InstancedMesh for color variations
- [ ] Cache material instances
- [ ] Use vertex colors instead of many materials
- [ ] Optimize shader code (avoid conditionals)

## Common Pitfalls

1. **Creating materials in render loop**: Extremely expensive
2. **Not disposing materials**: Memory leaks
3. **Too many unique materials**: Increases draw calls
4. **Excessive texture maps**: High memory usage
5. **Unnecessary needsUpdate calls**: Forces recompilation
6. **Transparent sorting issues**: Use renderOrder

## Performance Tips

- Share materials across meshes (reduces draw calls)
- Use `MeshLambertMaterial` on mobile instead of `MeshStandardMaterial`
- Limit material count to <50 unique materials
- Use material pooling for dynamic objects
- Disable features you don't need (shadows, fog, etc.)
- Use `side: THREE.FrontSide` when possible (default)
- Set `depthTest: true` and `depthWrite: true` for opaque objects
- Use `InstancedMesh` with `instanceColor` for color variations

## Related Skills

- `threejs-texture-management` - Texture loading and optimization
- `threejs-shaders` - Advanced shader techniques
- `mobile-performance` - Mobile-specific optimizations
- `threejs-scene-setup` - Scene and rendering setup


## Skill: `threejs-materials-lighting`
*Source: awesome-gamedev-agent-skills-main*

# three.js materials and lighting

Makes three.js surfaces read correctly: the right material, a light rig, working shadows and
image-based lighting (IBL). Patterns target **r188**. Lighting has been physically based
since r155, so intensities from older tutorials look far too dark.

## When to use

- A mesh renders black or flat, a material choice is needed, lights or shadows are being
  added, or environment reflections (IBL) are being set up.
- Code constructs `MeshStandardMaterial`, `DirectionalLight` and similar, or sets
  `renderer.shadowMap.enabled`, `scene.environment` or `renderer.toneMapping`.
- Not for the renderer, camera and loop (`threejs-scene-setup`), loading models
  (`threejs-gltf-loading`), or custom GLSL and node shaders (`shader-programming` for the
  technique).

## Workflow

1. **Rule out geometry first.** Swap the material for `MeshNormalMaterial`. If the mesh is
   still missing, the problem is the camera, scale or loading, not lighting.
2. **Default to `MeshStandardMaterial`.** It reacts to lights and `scene.environment` and
   matches glTF's PBR model. Use `MeshPhysicalMaterial` only for clearcoat, transmission or
   sheen, and `MeshBasicMaterial` for unlit UI, sprites and flat colour.
3. **Light the scene**: an environment map or a hemisphere fill, plus one directional key
   light. Start the key at about 2 to 3. With an environment map, leave the fill out or keep
   it low: since r188 both reflect on standard and physical materials.
4. **Turn on shadows in three places**: the renderer, the light, and each mesh's
   `castShadow` / `receiveShadow`. Then fit the light's shadow camera to the play area.
5. **Tag colour textures sRGB** and leave data maps (normal, roughness, metalness) linear.
6. **Choose a tone mapping curve** once, and finish any post-processing chain with
   `OutputPass`.
7. **Verify** with [Verify](#verify).

## Patterns

### 1. PBR material under a key and fill

```js
import * as THREE from 'three';

const material = new THREE.MeshStandardMaterial({
  color: 0xcc4444,
  roughness: 0.5, // 0 = mirror, 1 = matte
  metalness: 0.0, // 0 = plastic, wood, skin; 1 = bare metal
});
scene.add(new THREE.Mesh(new THREE.SphereGeometry(1, 32, 16), material));

scene.add(new THREE.HemisphereLight(0xbbddff, 0x443322, 1.0)); // sky, ground, intensity
const key = new THREE.DirectionalLight(0xffffff, 2.5);
key.position.set(5, 10, 7);
scene.add(key);
```

### 2. Unlit material with a colour texture

```js
const tex = new THREE.TextureLoader().load('assets/logo.png');
tex.colorSpace = THREE.SRGBColorSpace; // colour maps are sRGB
const logo = new THREE.MeshBasicMaterial({ map: tex, transparent: true }); // ignores lights
```

### 3. Shadows with a fitted shadow camera

```js
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFShadowMap;      // soft since r182

const sun = new THREE.DirectionalLight(0xffffff, 3);
sun.position.set(8, 12, 6);
sun.castShadow = true;
sun.shadow.mapSize.set(2048, 2048);                // default 512
const cam = sun.shadow.camera;                     // orthographic for a DirectionalLight
cam.near = 1; cam.far = 40;
cam.left = -15; cam.right = 15; cam.top = 15; cam.bottom = -15;
scene.add(sun);
// scene.add(new THREE.CameraHelper(cam));         // draw the frustum while tuning

mesh.castShadow = true;
ground.receiveShadow = true;
```

For a level larger than the shadow frustum, move the light and its `target` with the player
each frame instead of growing the frustum, which spreads the same map over more ground. Add
the target to the scene (`scene.add(sun.target)`) so its world matrix updates.

### 4. PBR texture set

```js
const loader = new THREE.TextureLoader();
const colorMap = loader.load('assets/brick_color.jpg');
colorMap.colorSpace = THREE.SRGBColorSpace;
const brick = new THREE.MeshStandardMaterial({
  map: colorMap,
  normalMap: loader.load('assets/brick_normal.jpg'),   // data maps stay linear
  roughnessMap: loader.load('assets/brick_rough.jpg'),
  metalness: 0,
});
```

### 5. Image-based lighting from an HDR file

```js
import { HDRLoader } from 'three/addons/loaders/HDRLoader.js'; // RGBELoader before r180

new HDRLoader().load('assets/studio.hdr', (hdr) => {
  hdr.mapping = THREE.EquirectangularReflectionMapping;
  scene.environment = hdr; // lights and reflects every PBR material
  scene.background = hdr;  // optional backdrop
});
renderer.toneMapping = THREE.ACESFilmicToneMapping; // default is NoToneMapping
renderer.toneMappingExposure = 1.0;
```

No HDR file? The reference shows `RoomEnvironment` through `PMREMGenerator`.

## Verify

1. `npm run build` (or `npx tsc --noEmit`) passes.
2. Probe the running **test build**. Make `renderer` and `scene` available to a temporary
   test entry point (`Object.assign(window, { renderer, scene })`). After scene loading,
   run the expression below through Playwright `page.evaluate`. Inspect the returned
   values alongside a rendered frame. Keep test globals out of the release build.

```js
(() => {
  const lights = [], casters = [], srgbMissing = [];
  window.scene.traverse((o) => {
    if (o.isLight) lights.push(`${o.type}:${o.intensity}${o.castShadow ? ':shadow' : ''}`);
    if (o.isMesh && o.castShadow) casters.push(o.name || o.type);
    for (const m of [].concat(o.material ?? [])) {
      if (m.map && m.map.colorSpace !== 'srgb') srgbMissing.push(m.name || m.type);
    }
  });
  return {
    lights,
    environment: !!window.scene.environment,
    shadowMap: window.renderer.shadowMap.enabled,
    shadowCasters: casters.length,
    toneMapping: window.renderer.toneMapping, // 0 = NoToneMapping
    colorMapsNotSRGB: srgbMissing,
  };
})();
```

   Expect at least one light or an environment, `shadowMap: true` with a `:shadow` light and
   at least one caster when shadows are wanted, and an empty `colorMapsNotSRGB`. Then take a screenshot and check that highlights face the
   key light and shadows land under objects.

## Gotchas

- **Mesh is pure black** → a lit material with no light and no `scene.environment`. Add one;
  confirm the geometry with `MeshNormalMaterial`. Before r188 a full metal also stayed black
  under only an `AmbientLight` or `HemisphereLight`; it needed an environment map.
- **Metals, wet or glossy dark surfaces turn brighter or greyer after upgrading to r188** →
  ambient and hemisphere lights now reflect on standard and physical materials. Lower that
  light's `intensity`. A smooth metal shows the hemisphere as a hard sky/ground line; give it
  an environment map instead.
- **`aoMap` looks weaker after upgrading to r188** → occlusion now lets light bounce, so pale
  surfaces and bright metals darken less. Darken or re-bake the map; keep `aoMapIntensity` at
  1 or below.
- **`SSAOPass`, `SAOPass`, `GTAOPass`, `SSRPass`, `TAARenderPass`, `Refractor` or `Water2` no
  longer imports** → r188 removed them from the addons. Stay on r187, or move to
  `WebGPURenderer`, which has `GTAONode`, `SSAONode` and `SSRNode`. `SSAARenderPass` replaces
  `TAARenderPass`. `UnrealBloomPass`, `OutputPass`, `Reflector` and `Water` are still there.
- **Too dark even with lights** → intensities from pre-r155 tutorials. Raise the key light to
  about 2 to 3 or add an environment map.
- **No shadows** → one of the three switches is missing: `renderer.shadowMap.enabled`,
  `light.castShadow`, or mesh `castShadow` / `receiveShadow`.
- **Shadows cut off or blocky** → the directional light's orthographic shadow camera does not
  cover the scene, or covers far too much. Fit `left/right/top/bottom/near/far`, raise
  `shadow.mapSize`, and view it with `CameraHelper`.
- **Shadow acne or floating shadows** → tune `shadow.bias` (small negative) and
  `shadow.normalBias`.
- **Colours washed out or too bright** → colour textures you load yourself need
  `colorSpace = THREE.SRGBColorSpace`; data maps stay linear. `GLTFLoader` already tags glTF
  textures.
- **Dark and untoned once post-processing is added** → tone mapping and the sRGB conversion
  run only when rendering straight to the canvas. End the `EffectComposer` chain with
  `OutputPass`.
- **Environment light too strong or weak** → scale it with `scene.environmentIntensity`;
  `material.envMapIntensity` only affects a material's own `envMap`.
- **`PCFSoftShadowMap` logs a warning** → since r182 `PCFShadowMap` is already soft and
  `PCFSoftShadowMap` falls back to it.
- **Point-light shadows tank the frame rate** → each renders the scene six times. Keep one
  shadow-casting directional light and fake the rest.

## References

- Read [`references/materials-lights-table.md`](references/materials-lights-table.md) when
  choosing among materials, looking up light parameters and units, fixing transparency
  sorting or `alphaTest` cutouts, building IBL from `RoomEnvironment` without an HDR file, or
  choosing a tone mapping curve with post-processing.

## Related skills

- `game-visuals` can help identify which highlight, reflection or shadow the player wants.
- `threejs-scene-setup`: renderer, camera and loop.
- For a black imported model, use `threejs-gltf-loading` to inspect the mesh materials in
  `gltf.scene`. Try a known light and environment before replacing the original textures.
- `shader-programming`: custom shader effects as a technique.

## Version notes

Last verified: 2026-12-27 against three r188 (npm `three@0.188.0`, published 2026-12-21). The
patterns ran on r187 and r188 side by side in headless Chromium.

- r155 made physically based lighting the default; r163 added `scene.environmentIntensity`;
  r180 deprecated `RGBELoader` in favour of `HDRLoader`; r182 made `PCFShadowMap` soft; r183 repositioned
  `RoomEnvironment`; r187 rebuilt PMREMs on cube render targets and removed
  `CubeUVReflectionMapping`, so IBL looks slightly different after an upgrade.
- r188 made ambient and hemisphere lights reflect
  ([#35580](https://github.com/mrdoob/three.js/pull/35580)), softened ambient occlusion
  ([#35586](https://github.com/mrdoob/three.js/pull/35586)) and stopped `LightProbe` from
  lighting anything (use `scene.environment`). Lambert and Phong materials, directional light
  and shadows render as in r187.
- Shadow `mapSize` still defaults to 512 in r188.
- Sources: [r188 release notes](https://github.com/mrdoob/three.js/releases/tag/r188),
  [Migration Guide 187→188](https://github.com/mrdoob/three.js/wiki/Migration-Guide#187--188),
  [r188 source](https://github.com/mrdoob/three.js/tree/r188/src).


## Skill: `threejs-math-utilities`
*Source: GameStudio-main*

# Three.js Math Utilities

## When to Use

Use this skill when:
- Implementing game mechanics (movement, rotation, physics)
- Working with vectors and quaternions
- Creating smooth interpolations and easing
- Generating curves and paths
- Calculating distances and angles
- Implementing collision detection helpers
- Building procedural generation

## Core Principles

1. **Use Built-in Math**: Three.js has extensive math utilities
2. **Performance**: Cache calculations, avoid unnecessary allocations
3. **Immutability**: Clone vectors before modifying when needed
4. **Readability**: Use descriptive variable names
5. **Precision**: Be aware of floating-point limitations
6. **Optimization**: Profile math-heavy operations

## Implementation

### 1. Vector Utilities

```typescript
// math/VectorUtils.ts
import * as THREE from 'three';

export class VectorUtils {
  // Distance utilities
  static distance2D(a: THREE.Vector3, b: THREE.Vector3): number {
    const dx = b.x - a.x;
    const dz = b.z - a.z;
    return Math.sqrt(dx * dx + dz * dz);
  }

  static distanceSquared2D(a: THREE.Vector3, b: THREE.Vector3): number {
    const dx = b.x - a.x;
    const dz = b.z - a.z;
    return dx * dx + dz * dz;
  }

  // Direction and angle
  static direction(from: THREE.Vector3, to: THREE.Vector3): THREE.Vector3 {
    return to.clone().sub(from).normalize();
  }

  static angleBetween(a: THREE.Vector3, b: THREE.Vector3): number {
    return Math.acos(THREE.MathUtils.clamp(a.dot(b), -1, 1));
  }

  static angle2D(from: THREE.Vector3, to: THREE.Vector3): number {
    return Math.atan2(to.z - from.z, to.x - from.x);
  }

  // Projection
  static projectOnPlane(vector: THREE.Vector3, planeNormal: THREE.Vector3): THREE.Vector3 {
    const projected = vector.clone();
    const distance = projected.dot(planeNormal);
    projected.sub(planeNormal.clone().multiplyScalar(distance));
    return projected;
  }

  static projectOnVector(vector: THREE.Vector3, onto: THREE.Vector3): THREE.Vector3 {
    const dot = vector.dot(onto);
    const lenSq = onto.lengthSq();
    return onto.clone().multiplyScalar(dot / lenSq);
  }

  // Random
  static randomInSphere(radius: number): THREE.Vector3 {
    const u = Math.random();
    const v = Math.random();
    const theta = 2 * Math.PI * u;
    const phi = Math.acos(2 * v - 1);
    const r = radius * Math.cbrt(Math.random());

    return new THREE.Vector3(
      r * Math.sin(phi) * Math.cos(theta),
      r * Math.sin(phi) * Math.sin(theta),
      r * Math.cos(phi)
    );
  }

  static randomInCircle(radius: number): THREE.Vector3 {
    const angle = Math.random() * Math.PI * 2;
    const r = Math.sqrt(Math.random()) * radius;
    return new THREE.Vector3(r * Math.cos(angle), 0, r * Math.sin(angle));
  }

  static randomOnSphere(radius: number): THREE.Vector3 {
    const u = Math.random();
    const v = Math.random();
    const theta = 2 * Math.PI * u;
    const phi = Math.acos(2 * v - 1);

    return new THREE.Vector3(
      radius * Math.sin(phi) * Math.cos(theta),
      radius * Math.sin(phi) * Math.sin(theta),
      radius * Math.cos(phi)
    );
  }

  // Clamping
  static clampLength(vector: THREE.Vector3, min: number, max: number): THREE.Vector3 {
    const length = vector.length();
    if (length === 0) return vector;

    const clamped = THREE.MathUtils.clamp(length, min, max);
    return vector.clone().multiplyScalar(clamped / length);
  }

  // Reflection
  static reflect(vector: THREE.Vector3, normal: THREE.Vector3): THREE.Vector3 {
    const dot = vector.dot(normal);
    return vector.clone().sub(normal.clone().multiplyScalar(2 * dot));
  }

  // Rotate around axis
  static rotateAroundAxis(
    vector: THREE.Vector3,
    axis: THREE.Vector3,
    angle: number
  ): THREE.Vector3 {
    const quaternion = new THREE.Quaternion();
    quaternion.setFromAxisAngle(axis, angle);
    return vector.clone().applyQuaternion(quaternion);
  }
}
```

### 2. Interpolation Utilities

```typescript
// math/InterpolationUtils.ts
import * as THREE from 'three';

export class InterpolationUtils {
  // Easing functions
  static easeInQuad(t: number): number {
    return t * t;
  }

  static easeOutQuad(t: number): number {
    return t * (2 - t);
  }

  static easeInOutQuad(t: number): number {
    return t < 0.5 ? 2 * t * t : -1 + (4 - 2 * t) * t;
  }

  static easeInCubic(t: number): number {
    return t * t * t;
  }

  static easeOutCubic(t: number): number {
    return --t * t * t + 1;
  }

  static easeInOutCubic(t: number): number {
    return t < 0.5 ? 4 * t * t * t : (t - 1) * (2 * t - 2) * (2 * t - 2) + 1;
  }

  static easeInElastic(t: number): number {
    return t === 0 ? 0 : t === 1 ? 1 : -Math.pow(2, 10 * (t - 1)) * Math.sin((t - 1.1) * 5 * Math.PI);
  }

  static easeOutElastic(t: number): number {
    return t === 0 ? 0 : t === 1 ? 1 : Math.pow(2, -10 * t) * Math.sin((t - 0.1) * 5 * Math.PI) + 1;
  }

  static smoothStep(min: number, max: number, value: number): number {
    const x = THREE.MathUtils.clamp((value - min) / (max - min), 0, 1);
    return x * x * (3 - 2 * x);
  }

  static smootherStep(min: number, max: number, value: number): number {
    const x = THREE.MathUtils.clamp((value - min) / (max - min), 0, 1);
    return x * x * x * (x * (x * 6 - 15) + 10);
  }

  // Vector interpolation
  static lerpVectors(
    a: THREE.Vector3,
    b: THREE.Vector3,
    t: number,
    easing?: (t: number) => number
  ): THREE.Vector3 {
    const easedT = easing ? easing(t) : t;
    return a.clone().lerp(b, easedT);
  }

  static slerpQuaternions(
    a: THREE.Quaternion,
    b: THREE.Quaternion,
    t: number,
    easing?: (t: number) => number
  ): THREE.Quaternion {
    const easedT = easing ? easing(t) : t;
    return a.clone().slerp(b, easedT);
  }

  // Spring interpolation
  static spring(
    current: number,
    target: number,
    velocity: { value: number },
    deltaTime: number,
    springConstant: number = 100,
    damping: number = 10
  ): number {
    const force = (target - current) * springConstant;
    const dampingForce = velocity.value * damping;
    const acceleration = force - dampingForce;

    velocity.value += acceleration * deltaTime;
    return current + velocity.value * deltaTime;
  }

  static springVector(
    current: THREE.Vector3,
    target: THREE.Vector3,
    velocity: THREE.Vector3,
    deltaTime: number,
    springConstant: number = 100,
    damping: number = 10
  ): THREE.Vector3 {
    const force = target.clone().sub(current).multiplyScalar(springConstant);
    const dampingForce = velocity.clone().multiplyScalar(damping);
    const acceleration = force.sub(dampingForce);

    velocity.add(acceleration.multiplyScalar(deltaTime));
    return current.clone().add(velocity.clone().multiplyScalar(deltaTime));
  }
}
```

### 3. Quaternion Utilities

```typescript
// math/QuaternionUtils.ts
import * as THREE from 'three';

export class QuaternionUtils {
  // Look rotation
  static lookRotation(forward: THREE.Vector3, up?: THREE.Vector3): THREE.Quaternion {
    const upVector = up || new THREE.Vector3(0, 1, 0);
    const matrix = new THREE.Matrix4();
    matrix.lookAt(new THREE.Vector3(), forward, upVector);
    return new THREE.Quaternion().setFromRotationMatrix(matrix);
  }

  // From-to rotation
  static fromToRotation(from: THREE.Vector3, to: THREE.Vector3): THREE.Quaternion {
    const axis = from.clone().cross(to).normalize();
    const angle = Math.acos(THREE.MathUtils.clamp(from.dot(to), -1, 1));
    return new THREE.Quaternion().setFromAxisAngle(axis, angle);
  }

  // Rotate towards
  static rotateTowards(
    from: THREE.Quaternion,
    to: THREE.Quaternion,
    maxRadians: number
  ): THREE.Quaternion {
    const angle = from.angleTo(to);
    if (angle === 0) return from.clone();

    const t = Math.min(1, maxRadians / angle);
    return from.clone().slerp(to, t);
  }

  // Angle between quaternions
  static angle(a: THREE.Quaternion, b: THREE.Quaternion): number {
    const dot = THREE.MathUtils.clamp(a.dot(b), -1, 1);
    return 2 * Math.acos(Math.abs(dot));
  }

  // Get forward/right/up vectors
  static getForward(quaternion: THREE.Quaternion): THREE.Vector3 {
    return new THREE.Vector3(0, 0, 1).applyQuaternion(quaternion);
  }

  static getRight(quaternion: THREE.Quaternion): THREE.Vector3 {
    return new THREE.Vector3(1, 0, 0).applyQuaternion(quaternion);
  }

  static getUp(quaternion: THREE.Quaternion): THREE.Vector3 {
    return new THREE.Vector3(0, 1, 0).applyQuaternion(quaternion);
  }

  // Euler angles
  static toEulerAngles(quaternion: THREE.Quaternion): { pitch: number; yaw: number; roll: number } {
    const euler = new THREE.Euler().setFromQuaternion(quaternion, 'YXZ');
    return {
      pitch: euler.x,
      yaw: euler.y,
      roll: euler.z,
    };
  }
}
```

### 4. Curve Utilities

```typescript
// math/CurveUtils.ts
import * as THREE from 'three';

export class CurveUtils {
  // Catmull-Rom spline
  static createCatmullRomPath(points: THREE.Vector3[]): THREE.CatmullRomCurve3 {
    return new THREE.CatmullRomCurve3(points);
  }

  // Bezier curve
  static createQuadraticBezier(
    start: THREE.Vector3,
    control: THREE.Vector3,
    end: THREE.Vector3
  ): THREE.QuadraticBezierCurve3 {
    return new THREE.QuadraticBezierCurve3(start, control, end);
  }

  static createCubicBezier(
    start: THREE.Vector3,
    control1: THREE.Vector3,
    control2: THREE.Vector3,
    end: THREE.Vector3
  ): THREE.CubicBezierCurve3 {
    return new THREE.CubicBezierCurve3(start, control1, control2, end);
  }

  // Arc
  static createArc(
    center: THREE.Vector3,
    radius: number,
    startAngle: number,
    endAngle: number,
    clockwise: boolean = false
  ): THREE.EllipseCurve {
    return new THREE.EllipseCurve(
      center.x,
      center.y,
      radius,
      radius,
      startAngle,
      endAngle,
      clockwise,
      0
    );
  }

  // Get points along curve
  static getPointsAlongCurve(curve: THREE.Curve<THREE.Vector3>, count: number): THREE.Vector3[] {
    return curve.getPoints(count);
  }

  // Get evenly spaced points
  static getEvenlySpacedPoints(
    curve: THREE.Curve<THREE.Vector3>,
    spacing: number
  ): THREE.Vector3[] {
    const length = curve.getLength();
    const count = Math.ceil(length / spacing);
    return curve.getSpacedPoints(count);
  }

  // Closest point on curve
  static closestPointOnCurve(
    curve: THREE.Curve<THREE.Vector3>,
    point: THREE.Vector3,
    divisions: number = 50
  ): { point: THREE.Vector3; t: number } {
    let minDistance = Infinity;
    let closestT = 0;
    let closestPoint = new THREE.Vector3();

    for (let i = 0; i <= divisions; i++) {
      const t = i / divisions;
      const curvePoint = curve.getPoint(t);
      const distance = point.distanceToSquared(curvePoint);

      if (distance < minDistance) {
        minDistance = distance;
        closestT = t;
        closestPoint = curvePoint;
      }
    }

    return { point: closestPoint, t: closestT };
  }
}
```

### 5. Collision Helpers

```typescript
// math/CollisionUtils.ts
import * as THREE from 'three';

export class CollisionUtils {
  // Sphere-sphere
  static sphereIntersectsSphere(
    center1: THREE.Vector3,
    radius1: number,
    center2: THREE.Vector3,
    radius2: number
  ): boolean {
    const distSq = center1.distanceToSquared(center2);
    const radiusSum = radius1 + radius2;
    return distSq <= radiusSum * radiusSum;
  }

  // Point-sphere
  static pointInSphere(point: THREE.Vector3, center: THREE.Vector3, radius: number): boolean {
    return point.distanceToSquared(center) <= radius * radius;
  }

  // Point-AABB
  static pointInAABB(point: THREE.Vector3, min: THREE.Vector3, max: THREE.Vector3): boolean {
    return (
      point.x >= min.x &&
      point.x <= max.x &&
      point.y >= min.y &&
      point.y <= max.y &&
      point.z >= min.z &&
      point.z <= max.z
    );
  }

  // AABB-AABB
  static aabbIntersectsAABB(
    min1: THREE.Vector3,
    max1: THREE.Vector3,
    min2: THREE.Vector3,
    max2: THREE.Vector3
  ): boolean {
    return (
      min1.x <= max2.x &&
      max1.x >= min2.x &&
      min1.y <= max2.y &&
      max1.y >= min2.y &&
      min1.z <= max2.z &&
      max1.z >= min2.z
    );
  }

  // Sphere-AABB
  static sphereIntersectsAABB(
    center: THREE.Vector3,
    radius: number,
    min: THREE.Vector3,
    max: THREE.Vector3
  ): boolean {
    const closestPoint = new THREE.Vector3(
      THREE.MathUtils.clamp(center.x, min.x, max.x),
      THREE.MathUtils.clamp(center.y, min.y, max.y),
      THREE.MathUtils.clamp(center.z, min.z, max.z)
    );

    return center.distanceToSquared(closestPoint) <= radius * radius;
  }

  // Ray-sphere
  static rayIntersectsSphere(
    rayOrigin: THREE.Vector3,
    rayDirection: THREE.Vector3,
    sphereCenter: THREE.Vector3,
    sphereRadius: number
  ): { hit: boolean; distance?: number; point?: THREE.Vector3 } {
    const oc = rayOrigin.clone().sub(sphereCenter);
    const a = rayDirection.dot(rayDirection);
    const b = 2 * oc.dot(rayDirection);
    const c = oc.dot(oc) - sphereRadius * sphereRadius;
    const discriminant = b * b - 4 * a * c;

    if (discriminant < 0) {
      return { hit: false };
    }

    const distance = (-b - Math.sqrt(discriminant)) / (2 * a);
    const point = rayOrigin.clone().add(rayDirection.clone().multiplyScalar(distance));

    return { hit: true, distance, point };
  }

  // Ray-plane
  static rayIntersectsPlane(
    rayOrigin: THREE.Vector3,
    rayDirection: THREE.Vector3,
    planePoint: THREE.Vector3,
    planeNormal: THREE.Vector3
  ): { hit: boolean; distance?: number; point?: THREE.Vector3 } {
    const denom = planeNormal.dot(rayDirection);

    if (Math.abs(denom) < 1e-6) {
      return { hit: false }; // Ray parallel to plane
    }

    const distance = planePoint.clone().sub(rayOrigin).dot(planeNormal) / denom;

    if (distance < 0) {
      return { hit: false }; // Plane behind ray
    }

    const point = rayOrigin.clone().add(rayDirection.clone().multiplyScalar(distance));

    return { hit: true, distance, point };
  }
}
```

## Usage Examples

```typescript
// Example 1: Vector operations
import { VectorUtils } from './math/VectorUtils';

const playerPos = new THREE.Vector3(0, 0, 0);
const enemyPos = new THREE.Vector3(10, 0, 5);

// Direction to enemy
const direction = VectorUtils.direction(playerPos, enemyPos);

// 2D distance (ignoring Y)
const distance = VectorUtils.distance2D(playerPos, enemyPos);

// Random position in circle around player
const randomPos = VectorUtils.randomInCircle(5);

// Example 2: Smooth interpolation
import { InterpolationUtils } from './math/InterpolationUtils';

// Smooth camera movement
const cameraVelocity = new THREE.Vector3();

function animate() {
  camera.position.copy(
    InterpolationUtils.springVector(
      camera.position,
      targetPosition,
      cameraVelocity,
      deltaTime,
      50, // Spring constant
      10  // Damping
    )
  );
}

// Example 3: Rotation utilities
import { QuaternionUtils } from './math/QuaternionUtils';

// Look at target
const lookRotation = QuaternionUtils.lookRotation(
  VectorUtils.direction(player.position, enemy.position)
);

// Smoothly rotate towards
player.quaternion.copy(
  QuaternionUtils.rotateTowards(
    player.quaternion,
    lookRotation,
    deltaTime * 2 // Max 2 radians per second
  )
);

// Example 4: Path following
import { CurveUtils } from './math/CurveUtils';

const waypoints = [
  new THREE.Vector3(0, 0, 0),
  new THREE.Vector3(10, 5, 0),
  new THREE.Vector3(20, 0, 10),
];

const path = CurveUtils.createCatmullRomPath(waypoints);

let pathProgress = 0;

function animate() {
  pathProgress += deltaTime * 0.1;
  if (pathProgress > 1) pathProgress = 0;

  const position = path.getPoint(pathProgress);
  enemy.position.copy(position);
}

// Example 5: Collision detection
import { CollisionUtils } from './math/CollisionUtils';

// Check if player hit enemy
if (
  CollisionUtils.sphereIntersectsSphere(
    player.position,
    1, // Player radius
    enemy.position,
    1.5 // Enemy radius
  )
) {
  console.log('Hit!');
}

// Check if projectile hit target
const hit = CollisionUtils.rayIntersectsSphere(
  projectile.position,
  projectile.velocity.clone().normalize(),
  target.position,
  target.radius
);

if (hit.hit) {
  console.log('Hit at distance:', hit.distance);
}
```

## Checklist

- [ ] Use Three.js built-in math utilities (Vector3, Quaternion, MathUtils)
- [ ] Cache frequently used calculations
- [ ] Use squared distances when possible (avoid sqrt)
- [ ] Clone vectors before modifying to avoid side effects
- [ ] Use appropriate data types (Vector2 for 2D, Vector3 for 3D)
- [ ] Profile math-heavy operations
- [ ] Use easing functions for smooth animations
- [ ] Implement object pooling for temporary vectors/quaternions
- [ ] Use quaternions for rotations (avoid gimbal lock)
- [ ] Test collision detection with edge cases

## Common Pitfalls

1. **Modifying input vectors**: Always clone before modifying
2. **Unnecessary allocations**: Reuse vectors in loops
3. **Sqrt in tight loops**: Use distanceSquared instead
4. **Gimbal lock with Euler angles**: Use quaternions
5. **Floating-point precision**: Use epsilon for comparisons
6. **Not normalizing directions**: Can cause scaling issues
7. **Dividing by zero**: Check for zero vectors/quaternions

## Performance Tips

### Vector Operations
- Use `distanceToSquared` instead of `distanceTo` when comparing distances
- Reuse vectors in update loops (don't create new ones)
- Use `copy()` instead of creating new vectors
- Cache frequently used calculations

### Quaternions
- Use `slerp` for smooth rotation, `lerp` for faster but less accurate
- Cache forward/right/up vectors if used multiple times per frame
- Use `setFromAxisAngle` instead of Euler angles

### Interpolation
- Use `lerp` for linear, `slerp` for quaternions
- Cache easing function results when possible
- Use cheaper easing functions (quad instead of elastic)

### Collision Detection
- Use broad-phase culling before detailed checks
- Check simpler shapes first (sphere before mesh)
- Use spatial partitioning for many objects
- Cache bounding volumes

## Related Skills

- `threejs-raycasting` - Advanced raycasting
- `collision-system` - Full collision system
- `ecs-component-patterns` - Using math in ECS
- `threejs-animation-systems` - Animation with math

## References

- Three.js Math: https://threejs.org/docs/#api/en/math/Math
- Vector3: https://threejs.org/docs/#api/en/math/Vector3
- Quaternion: https://threejs.org/docs/#api/en/math/Quaternion
- Curves: https://threejs.org/docs/#api/en/extras/curves/Curve


## Skill: `threejs-model-loading`
*Source: GameStudio-main*

# Three.js Model Loading

## When to Use

Use this skill when:
- Loading 3D models from external files
- Implementing asset loading systems
- Optimizing model size for mobile
- Setting up progressive loading
- Managing model memory

## Core Principles

1. **GLTF Preferred**: Use GLTF/GLB as primary format
2. **Compression**: Draco/MeshOpt for smaller files
3. **Progressive Loading**: Load low-res first, upgrade later
4. **Asset Management**: Cache and reuse loaded models
5. **Error Handling**: Graceful fallbacks for loading failures
6. **Mobile Optimization**: Reduce poly count and texture size

## Implementation

### 1. Model Loader Manager

```typescript
import * as THREE from 'three';
import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader';
import { FBXLoader } from 'three/examples/jsm/loaders/FBXLoader';
import { OBJLoader } from 'three/examples/jsm/loaders/OBJLoader';
import { DRACOLoader } from 'three/examples/jsm/loaders/DRACOLoader';

export interface LoadedModel {
  scene: THREE.Object3D;
  animations: THREE.AnimationClip[];
  materials: THREE.Material[];
  meshes: THREE.Mesh[];
}

export class ModelLoader {
  private gltfLoader: GLTFLoader;
  private fbxLoader: FBXLoader;
  private objLoader: OBJLoader;
  private loadingManager: THREE.LoadingManager;
  private cache = new Map<string, LoadedModel>();

  constructor(
    onProgress?: (url: string, loaded: number, total: number) => void
  ) {
    this.loadingManager = new THREE.LoadingManager();

    if (onProgress) {
      this.loadingManager.onProgress = onProgress;
    }

    // GLTF loader with Draco compression
    this.gltfLoader = new GLTFLoader(this.loadingManager);
    const dracoLoader = new DRACOLoader();
    dracoLoader.setDecoderPath('/draco/');
    this.gltfLoader.setDRACOLoader(dracoLoader);

    this.fbxLoader = new FBXLoader(this.loadingManager);
    this.objLoader = new OBJLoader(this.loadingManager);
  }

  /**
   * Load GLTF model
   */
  async loadGLTF(url: string): Promise<LoadedModel> {
    // Check cache
    if (this.cache.has(url)) {
      return this.cloneModel(this.cache.get(url)!);
    }

    return new Promise((resolve, reject) => {
      this.gltfLoader.load(
        url,
        (gltf) => {
          const model: LoadedModel = {
            scene: gltf.scene,
            animations: gltf.animations,
            materials: this.extractMaterials(gltf.scene),
            meshes: this.extractMeshes(gltf.scene),
          };

          // Optimize model
          this.optimizeModel(model);

          // Cache
          this.cache.set(url, model);

          resolve(this.cloneModel(model));
        },
        undefined,
        reject
      );
    });
  }

  /**
   * Load FBX model
   */
  async loadFBX(url: string): Promise<LoadedModel> {
    if (this.cache.has(url)) {
      return this.cloneModel(this.cache.get(url)!);
    }

    return new Promise((resolve, reject) => {
      this.fbxLoader.load(
        url,
        (fbx) => {
          const model: LoadedModel = {
            scene: fbx,
            animations: fbx.animations || [],
            materials: this.extractMaterials(fbx),
            meshes: this.extractMeshes(fbx),
          };

          this.optimizeModel(model);
          this.cache.set(url, model);

          resolve(this.cloneModel(model));
        },
        undefined,
        reject
      );
    });
  }

  /**
   * Load OBJ model
   */
  async loadOBJ(url: string, mtlUrl?: string): Promise<LoadedModel> {
    if (this.cache.has(url)) {
      return this.cloneModel(this.cache.get(url)!);
    }

    return new Promise((resolve, reject) => {
      this.objLoader.load(
        url,
        (obj) => {
          const model: LoadedModel = {
            scene: obj,
            animations: [],
            materials: this.extractMaterials(obj),
            meshes: this.extractMeshes(obj),
          };

          this.optimizeModel(model);
          this.cache.set(url, model);

          resolve(this.cloneModel(model));
        },
        undefined,
        reject
      );
    });
  }

  /**
   * Load multiple models in parallel
   */
  async loadMultiple(urls: string[]): Promise<LoadedModel[]> {
    const promises = urls.map(url => {
      const ext = url.split('.').pop()?.toLowerCase();

      switch (ext) {
        case 'gltf':
        case 'glb':
          return this.loadGLTF(url);
        case 'fbx':
          return this.loadFBX(url);
        case 'obj':
          return this.loadOBJ(url);
        default:
          return Promise.reject(new Error(`Unsupported format: ${ext}`));
      }
    });

    return Promise.all(promises);
  }

  private extractMaterials(object: THREE.Object3D): THREE.Material[] {
    const materials: THREE.Material[] = [];

    object.traverse((child) => {
      if ((child as THREE.Mesh).isMesh) {
        const mesh = child as THREE.Mesh;
        if (Array.isArray(mesh.material)) {
          materials.push(...mesh.material);
        } else {
          materials.push(mesh.material);
        }
      }
    });

    return materials;
  }

  private extractMeshes(object: THREE.Object3D): THREE.Mesh[] {
    const meshes: THREE.Mesh[] = [];

    object.traverse((child) => {
      if ((child as THREE.Mesh).isMesh) {
        meshes.push(child as THREE.Mesh);
      }
    });

    return meshes;
  }

  private optimizeModel(model: LoadedModel): void {
    // Enable shadows
    model.scene.traverse((child) => {
      if ((child as THREE.Mesh).isMesh) {
        child.castShadow = true;
        child.receiveShadow = true;
      }
    });

    // Optimize materials
    model.materials.forEach((material) => {
      // Force double-sided to false if not needed
      if (material.side === THREE.DoubleSide) {
        material.side = THREE.FrontSide;
      }
    });
  }

  private cloneModel(model: LoadedModel): LoadedModel {
    return {
      scene: model.scene.clone(),
      animations: [...model.animations],
      materials: model.materials.map(m => m.clone()),
      meshes: [...model.meshes],
    };
  }

  /**
   * Get cached model
   */
  getCached(url: string): LoadedModel | undefined {
    return this.cache.get(url);
  }

  /**
   * Clear cache
   */
  clearCache(): void {
    this.cache.forEach(model => {
      model.materials.forEach(m => m.dispose());
      model.meshes.forEach(m => m.geometry.dispose());
    });
    this.cache.clear();
  }

  /**
   * Dispose specific model
   */
  dispose(url: string): void {
    const model = this.cache.get(url);
    if (model) {
      model.materials.forEach(m => m.dispose());
      model.meshes.forEach(m => m.geometry.dispose());
      this.cache.delete(url);
    }
  }
}
```

### 2. Progressive Loading

```typescript
export class ProgressiveModelLoader {
  private modelLoader: ModelLoader;
  private lowResCache = new Map<string, LoadedModel>();

  constructor() {
    this.modelLoader = new ModelLoader();
  }

  /**
   * Load low-res first, then high-res
   */
  async loadProgressive(
    lowResUrl: string,
    highResUrl: string,
    onLowResLoaded?: (model: LoadedModel) => void
  ): Promise<LoadedModel> {
    // Load low-res immediately
    const lowRes = await this.modelLoader.loadGLTF(lowResUrl);
    this.lowResCache.set(highResUrl, lowRes);

    onLowResLoaded?.(lowRes);

    // Load high-res in background
    const highRes = await this.modelLoader.loadGLTF(highResUrl);

    return highRes;
  }

  /**
   * Get low-res while high-res loads
   */
  getLowRes(highResUrl: string): LoadedModel | undefined {
    return this.lowResCache.get(highResUrl);
  }
}
```

### 3. Model Pool

```typescript
export class ModelPool {
  private pool = new Map<string, LoadedModel[]>();
  private modelLoader: ModelLoader;

  constructor() {
    this.modelLoader = new ModelLoader();
  }

  /**
   * Pre-load models into pool
   */
  async preload(url: string, count: number): Promise<void> {
    const models: LoadedModel[] = [];

    for (let i = 0; i < count; i++) {
      const model = await this.modelLoader.loadGLTF(url);
      models.push(model);
    }

    this.pool.set(url, models);
  }

  /**
   * Acquire model from pool
   */
  acquire(url: string): LoadedModel | null {
    const models = this.pool.get(url);
    if (!models || models.length === 0) return null;

    return models.pop()!;
  }

  /**
   * Return model to pool
   */
  release(url: string, model: LoadedModel): void {
    const models = this.pool.get(url) || [];
    models.push(model);
    this.pool.set(url, models);
  }

  /**
   * Get pool size
   */
  getPoolSize(url: string): number {
    return this.pool.get(url)?.length || 0;
  }

  dispose(): void {
    this.pool.clear();
  }
}
```

### 4. Mobile Model Optimizer

```typescript
export class MobileModelOptimizer {
  /**
   * Optimize model for mobile
   */
  static optimize(model: LoadedModel, tier: 'low' | 'medium' | 'high'): void {
    const settings = {
      low: {
        simplifyFactor: 0.5,
        maxTextureSize: 512,
        shadowQuality: false,
      },
      medium: {
        simplifyFactor: 0.75,
        maxTextureSize: 1024,
        shadowQuality: true,
      },
      high: {
        simplifyFactor: 1.0,
        maxTextureSize: 2048,
        shadowQuality: true,
      },
    };

    const config = settings[tier];

    // Optimize meshes
    model.meshes.forEach(mesh => {
      // Simplify geometry if needed
      // Note: Requires SimplifyModifier
      // mesh.geometry = simplifyGeometry(mesh.geometry, config.simplifyFactor);

      // Disable shadows on low-end
      if (!config.shadowQuality) {
        mesh.castShadow = false;
        mesh.receiveShadow = false;
      }
    });

    // Optimize materials
    model.materials.forEach(material => {
      if (material instanceof THREE.MeshStandardMaterial) {
        // Reduce texture sizes
        ['map', 'normalMap', 'roughnessMap', 'metalnessMap'].forEach(prop => {
          const texture = (material as any)[prop] as THREE.Texture;
          if (texture && texture.image) {
            this.resizeTexture(texture, config.maxTextureSize);
          }
        });

        // Disable expensive features on low-end
        if (tier === 'low') {
          material.envMap = null;
          material.normalMap = null;
        }
      }
    });
  }

  private static resizeTexture(texture: THREE.Texture, maxSize: number): void {
    const image = texture.image;
    if (!image || !image.width) return;

    if (image.width > maxSize || image.height > maxSize) {
      const canvas = document.createElement('canvas');
      const scale = maxSize / Math.max(image.width, image.height);

      canvas.width = Math.floor(image.width * scale);
      canvas.height = Math.floor(image.height * scale);

      const ctx = canvas.getContext('2d')!;
      ctx.drawImage(image, 0, 0, canvas.width, canvas.height);

      texture.image = canvas;
      texture.needsUpdate = true;
    }
  }
}
```

## Usage Examples

```typescript
// Basic loading
const loader = new ModelLoader((url, loaded, total) => {
  console.log(`Loading: ${(loaded / total * 100).toFixed(0)}%`);
});

const model = await loader.loadGLTF('/models/character.glb');
scene.add(model.scene);

// Progressive loading
const progressiveLoader = new ProgressiveModelLoader();

const model = await progressiveLoader.loadProgressive(
  '/models/character_low.glb',
  '/models/character_high.glb',
  (lowRes) => {
    // Show low-res immediately
    scene.add(lowRes.scene);
  }
);

// Replace with high-res when ready
scene.remove(lowResModel.scene);
scene.add(model.scene);

// Model pooling
const pool = new ModelPool();
await pool.preload('/models/enemy.glb', 10);

// Spawn enemies from pool
const enemy = pool.acquire('/models/enemy.glb');
if (enemy) {
  scene.add(enemy.scene);
}

// Return to pool when destroyed
pool.release('/models/enemy.glb', enemy);

// Mobile optimization
const model = await loader.loadGLTF('/models/game.glb');
const tier = detectDeviceTier();
MobileModelOptimizer.optimize(model, tier);
```

## Checklist

- [ ] Use GLTF/GLB as primary format
- [ ] Enable Draco compression for smaller files
- [ ] Implement loading progress indicators
- [ ] Cache loaded models for reuse
- [ ] Clone models instead of reloading
- [ ] Optimize models for target device tier
- [ ] Reduce texture sizes on mobile
- [ ] Implement model pooling for repeated models
- [ ] Handle loading errors gracefully
- [ ] Dispose models when no longer needed
- [ ] Use progressive loading for large models
- [ ] Test on actual mobile devices

## Common Pitfalls

1. **Not caching models**: Reloading same model multiple times
2. **Not cloning**: Modifying shared model instance
3. **Large textures on mobile**: OOM crashes
4. **Not disposing**: Memory leaks
5. **Missing Draco decoder**: Compressed models fail
6. **Blocking main thread**: Loading freezes UI

## Performance Tips

- Use Draco compression (70-90% smaller files)
- Combine multiple models into single GLTF
- Use texture atlases to reduce draw calls
- Implement model LOD (swap models by distance)
- Pool frequently spawned models
- Load models asynchronously (Web Workers)
- Use progressive loading for large scenes
- Keep poly count under 50K on mobile
- Limit texture size to 1024x1024 on mobile

## Related Skills

- `threejs-animation-systems` - Animating loaded models
- `threejs-texture-management` - Texture optimization
- `web3d-asset-pipeline` - Asset loading strategies
- `mobile-performance` - Mobile optimization


## Skill: `threejs-particles`
*Source: GameStudio-main*

# Three.js Particles

## When to Use

Use this skill when:
- Creating particle effects (fire, smoke, rain, snow)
- Implementing explosion/impact effects
- Building magic/ability visual effects
- Creating ambient particles (dust, sparkles)
- Optimizing particle rendering for mobile
- Managing large particle counts (1000+)

## Core Principles

1. **GPU Acceleration**: Use Points or InstancedMesh for performance
2. **Particle Pooling**: Reuse particles instead of creating/destroying
3. **Batching**: Group similar particles in one draw call
4. **LOD**: Reduce particle count at distance
5. **Culling**: Don't update off-screen particles
6. **Mobile Limits**: Cap at 100-500 particles on mobile

## Implementation

### 1. Basic Particle System

```typescript
// particles/ParticleSystem.ts
import * as THREE from 'three';

export interface ParticleConfig {
  count?: number;
  texture?: THREE.Texture;
  color?: THREE.Color;
  size?: number;
  sizeAttenuation?: boolean;
  transparent?: boolean;
  blending?: THREE.Blending;
  depthWrite?: boolean;
}

export interface Particle {
  position: THREE.Vector3;
  velocity: THREE.Vector3;
  acceleration: THREE.Vector3;
  lifetime: number;
  age: number;
  size: number;
  color: THREE.Color;
  alpha: number;
}

export class ParticleSystem {
  private geometry: THREE.BufferGeometry;
  private material: THREE.PointsMaterial;
  private points: THREE.Points;
  private particles: Particle[] = [];
  private count: number;

  private positions: Float32Array;
  private colors: Float32Array;
  private sizes: Float32Array;

  constructor(config: ParticleConfig = {}) {
    this.count = config.count ?? 1000;

    // Create buffers
    this.positions = new Float32Array(this.count * 3);
    this.colors = new Float32Array(this.count * 3);
    this.sizes = new Float32Array(this.count);

    // Geometry
    this.geometry = new THREE.BufferGeometry();
    this.geometry.setAttribute(
      'position',
      new THREE.BufferAttribute(this.positions, 3)
    );
    this.geometry.setAttribute('color', new THREE.BufferAttribute(this.colors, 3));
    this.geometry.setAttribute('size', new THREE.BufferAttribute(this.sizes, 1));

    // Material
    this.material = new THREE.PointsMaterial({
      size: config.size ?? 0.1,
      sizeAttenuation: config.sizeAttenuation ?? true,
      transparent: config.transparent ?? true,
      vertexColors: true,
      blending: config.blending ?? THREE.AdditiveBlending,
      depthWrite: config.depthWrite ?? false,
      map: config.texture,
    });

    // Points
    this.points = new THREE.Points(this.geometry, this.material);

    // Initialize particle pool
    for (let i = 0; i < this.count; i++) {
      this.particles.push({
        position: new THREE.Vector3(),
        velocity: new THREE.Vector3(),
        acceleration: new THREE.Vector3(),
        lifetime: 0,
        age: Number.MAX_VALUE, // Inactive
        size: 0.1,
        color: new THREE.Color(0xffffff),
        alpha: 1,
      });
    }
  }

  emit(
    position: THREE.Vector3,
    velocity: THREE.Vector3,
    lifetime: number,
    options: {
      size?: number;
      color?: THREE.Color;
      alpha?: number;
      acceleration?: THREE.Vector3;
    } = {}
  ): void {
    // Find inactive particle
    const particle = this.particles.find((p) => p.age >= p.lifetime);
    if (!particle) return;

    // Reset particle
    particle.position.copy(position);
    particle.velocity.copy(velocity);
    particle.acceleration.copy(options.acceleration || new THREE.Vector3(0, 0, 0));
    particle.lifetime = lifetime;
    particle.age = 0;
    particle.size = options.size ?? 0.1;
    particle.color.copy(options.color || new THREE.Color(0xffffff));
    particle.alpha = options.alpha ?? 1;
  }

  update(deltaTime: number): void {
    let activeCount = 0;

    for (let i = 0; i < this.count; i++) {
      const particle = this.particles[i];

      if (particle.age >= particle.lifetime) {
        // Inactive - move far away
        this.positions[i * 3] = 1000000;
        this.positions[i * 3 + 1] = 1000000;
        this.positions[i * 3 + 2] = 1000000;
        continue;
      }

      // Update physics
      particle.velocity.add(particle.acceleration.clone().multiplyScalar(deltaTime));
      particle.position.add(particle.velocity.clone().multiplyScalar(deltaTime));
      particle.age += deltaTime;

      // Update buffers
      this.positions[i * 3] = particle.position.x;
      this.positions[i * 3 + 1] = particle.position.y;
      this.positions[i * 3 + 2] = particle.position.z;

      this.colors[i * 3] = particle.color.r;
      this.colors[i * 3 + 1] = particle.color.g;
      this.colors[i * 3 + 2] = particle.color.b;

      // Fade out over lifetime
      const lifetimeRatio = particle.age / particle.lifetime;
      this.material.opacity = particle.alpha * (1 - lifetimeRatio);

      this.sizes[i] = particle.size;

      activeCount++;
    }

    // Mark buffers for update
    this.geometry.attributes.position.needsUpdate = true;
    this.geometry.attributes.color.needsUpdate = true;
    this.geometry.attributes.size.needsUpdate = true;

    // Update draw range for performance
    this.geometry.setDrawRange(0, activeCount);
  }

  getMesh(): THREE.Points {
    return this.points;
  }

  dispose(): void {
    this.geometry.dispose();
    this.material.dispose();
  }
}
```

### 2. Particle Emitter

```typescript
// particles/ParticleEmitter.ts
import * as THREE from 'three';
import { ParticleSystem } from './ParticleSystem';

export interface EmitterConfig {
  rate?: number; // Particles per second
  lifetime?: number; // Particle lifetime in seconds
  position?: THREE.Vector3;
  positionSpread?: THREE.Vector3;
  velocity?: THREE.Vector3;
  velocitySpread?: THREE.Vector3;
  acceleration?: THREE.Vector3;
  size?: number;
  sizeSpread?: number;
  color?: THREE.Color;
  colorSpread?: THREE.Color;
  texture?: THREE.Texture;
  blending?: THREE.Blending;
}

export class ParticleEmitter {
  private particleSystem: ParticleSystem;
  private config: Required<EmitterConfig>;
  private emitTimer = 0;
  private enabled = true;

  constructor(particleSystem: ParticleSystem, config: EmitterConfig = {}) {
    this.particleSystem = particleSystem;

    this.config = {
      rate: config.rate ?? 10,
      lifetime: config.lifetime ?? 1,
      position: config.position ?? new THREE.Vector3(),
      positionSpread: config.positionSpread ?? new THREE.Vector3(0.1, 0.1, 0.1),
      velocity: config.velocity ?? new THREE.Vector3(0, 1, 0),
      velocitySpread: config.velocitySpread ?? new THREE.Vector3(0.1, 0.1, 0.1),
      acceleration: config.acceleration ?? new THREE.Vector3(0, -1, 0),
      size: config.size ?? 0.1,
      sizeSpread: config.sizeSpread ?? 0.05,
      color: config.color ?? new THREE.Color(0xffffff),
      colorSpread: config.colorSpread ?? new THREE.Color(0, 0, 0),
      texture: config.texture ?? null,
      blending: config.blending ?? THREE.AdditiveBlending,
    };
  }

  update(deltaTime: number): void {
    if (!this.enabled) return;

    this.emitTimer += deltaTime;

    const emitInterval = 1 / this.config.rate;

    while (this.emitTimer >= emitInterval) {
      this.emitParticle();
      this.emitTimer -= emitInterval;
    }
  }

  private emitParticle(): void {
    const position = this.config.position.clone().add(
      new THREE.Vector3(
        (Math.random() - 0.5) * this.config.positionSpread.x,
        (Math.random() - 0.5) * this.config.positionSpread.y,
        (Math.random() - 0.5) * this.config.positionSpread.z
      )
    );

    const velocity = this.config.velocity.clone().add(
      new THREE.Vector3(
        (Math.random() - 0.5) * this.config.velocitySpread.x,
        (Math.random() - 0.5) * this.config.velocitySpread.y,
        (Math.random() - 0.5) * this.config.velocitySpread.z
      )
    );

    const size = this.config.size + (Math.random() - 0.5) * this.config.sizeSpread;

    const color = this.config.color.clone().add(
      new THREE.Color(
        (Math.random() - 0.5) * this.config.colorSpread.r,
        (Math.random() - 0.5) * this.config.colorSpread.g,
        (Math.random() - 0.5) * this.config.colorSpread.b
      )
    );

    this.particleSystem.emit(position, velocity, this.config.lifetime, {
      size,
      color,
      acceleration: this.config.acceleration,
    });
  }

  setPosition(position: THREE.Vector3): void {
    this.config.position.copy(position);
  }

  setEnabled(enabled: boolean): void {
    this.enabled = enabled;
  }

  burst(count: number): void {
    for (let i = 0; i < count; i++) {
      this.emitParticle();
    }
  }
}
```

### 3. GPU Particle System (Custom Shader)

```typescript
// particles/GPUParticleSystem.ts
import * as THREE from 'three';

export class GPUParticleSystem {
  private geometry: THREE.BufferGeometry;
  private material: THREE.ShaderMaterial;
  private points: THREE.Points;
  private count: number;

  constructor(count: number) {
    this.count = count;

    // Buffers
    const positions = new Float32Array(count * 3);
    const velocities = new Float32Array(count * 3);
    const lifetimes = new Float32Array(count);
    const ages = new Float32Array(count);

    // Random initialization
    for (let i = 0; i < count; i++) {
      positions[i * 3] = (Math.random() - 0.5) * 10;
      positions[i * 3 + 1] = Math.random() * 10;
      positions[i * 3 + 2] = (Math.random() - 0.5) * 10;

      velocities[i * 3] = (Math.random() - 0.5) * 0.5;
      velocities[i * 3 + 1] = Math.random() * 2;
      velocities[i * 3 + 2] = (Math.random() - 0.5) * 0.5;

      lifetimes[i] = 1 + Math.random() * 2;
      ages[i] = Math.random() * lifetimes[i];
    }

    // Geometry
    this.geometry = new THREE.BufferGeometry();
    this.geometry.setAttribute('position', new THREE.BufferAttribute(positions, 3));
    this.geometry.setAttribute('velocity', new THREE.BufferAttribute(velocities, 3));
    this.geometry.setAttribute('lifetime', new THREE.BufferAttribute(lifetimes, 1));
    this.geometry.setAttribute('age', new THREE.BufferAttribute(ages, 1));

    // Shader material
    this.material = new THREE.ShaderMaterial({
      uniforms: {
        time: { value: 0 },
        deltaTime: { value: 0 },
        gravity: { value: new THREE.Vector3(0, -9.8, 0) },
      },
      vertexShader: `
        attribute vec3 velocity;
        attribute float lifetime;
        attribute float age;

        uniform float time;
        uniform float deltaTime;
        uniform vec3 gravity;

        varying float vLifetimeRatio;

        void main() {
          vLifetimeRatio = age / lifetime;

          vec3 pos = position;
          pos += velocity * age;
          pos += 0.5 * gravity * age * age;

          vec4 mvPosition = modelViewMatrix * vec4(pos, 1.0);
          gl_Position = projectionMatrix * mvPosition;

          gl_PointSize = 50.0 * (1.0 - vLifetimeRatio) / -mvPosition.z;
        }
      `,
      fragmentShader: `
        varying float vLifetimeRatio;

        void main() {
          float alpha = 1.0 - vLifetimeRatio;
          float dist = length(gl_PointCoord - vec2(0.5));

          if (dist > 0.5) discard;

          gl_FragColor = vec4(1.0, 0.5, 0.0, alpha * (1.0 - dist * 2.0));
        }
      `,
      transparent: true,
      blending: THREE.AdditiveBlending,
      depthWrite: false,
    });

    this.points = new THREE.Points(this.geometry, this.material);
  }

  update(deltaTime: number): void {
    this.material.uniforms.deltaTime.value = deltaTime;
    this.material.uniforms.time.value += deltaTime;

    const ages = this.geometry.attributes.age.array as Float32Array;
    const lifetimes = this.geometry.attributes.lifetime.array as Float32Array;

    for (let i = 0; i < this.count; i++) {
      ages[i] += deltaTime;

      if (ages[i] >= lifetimes[i]) {
        ages[i] = 0;
      }
    }

    this.geometry.attributes.age.needsUpdate = true;
  }

  getMesh(): THREE.Points {
    return this.points;
  }

  dispose(): void {
    this.geometry.dispose();
    this.material.dispose();
  }
}
```

### 4. Particle Effect Presets

```typescript
// particles/ParticlePresets.ts
import * as THREE from 'three';
import { EmitterConfig } from './ParticleEmitter';

export const ParticlePresets = {
  fire: {
    rate: 50,
    lifetime: 1.5,
    positionSpread: new THREE.Vector3(0.2, 0, 0.2),
    velocity: new THREE.Vector3(0, 2, 0),
    velocitySpread: new THREE.Vector3(0.5, 1, 0.5),
    acceleration: new THREE.Vector3(0, 0.5, 0),
    size: 0.3,
    sizeSpread: 0.1,
    color: new THREE.Color(0xff4400),
    colorSpread: new THREE.Color(0.2, 0.1, 0),
    blending: THREE.AdditiveBlending,
  } as EmitterConfig,

  smoke: {
    rate: 20,
    lifetime: 3,
    positionSpread: new THREE.Vector3(0.1, 0, 0.1),
    velocity: new THREE.Vector3(0, 1, 0),
    velocitySpread: new THREE.Vector3(0.2, 0.5, 0.2),
    acceleration: new THREE.Vector3(0, 0.1, 0),
    size: 0.5,
    sizeSpread: 0.2,
    color: new THREE.Color(0x666666),
    colorSpread: new THREE.Color(0.1, 0.1, 0.1),
    blending: THREE.NormalBlending,
  } as EmitterConfig,

  rain: {
    rate: 100,
    lifetime: 2,
    positionSpread: new THREE.Vector3(5, 0, 5),
    velocity: new THREE.Vector3(0, -10, 0),
    velocitySpread: new THREE.Vector3(0.5, 1, 0.5),
    acceleration: new THREE.Vector3(0, -5, 0),
    size: 0.05,
    sizeSpread: 0.01,
    color: new THREE.Color(0x4488ff),
    colorSpread: new THREE.Color(0, 0, 0),
    blending: THREE.AdditiveBlending,
  } as EmitterConfig,

  snow: {
    rate: 50,
    lifetime: 5,
    positionSpread: new THREE.Vector3(5, 0, 5),
    velocity: new THREE.Vector3(0, -1, 0),
    velocitySpread: new THREE.Vector3(0.5, 0.2, 0.5),
    acceleration: new THREE.Vector3(0, -0.1, 0),
    size: 0.1,
    sizeSpread: 0.05,
    color: new THREE.Color(0xffffff),
    colorSpread: new THREE.Color(0, 0, 0),
    blending: THREE.NormalBlending,
  } as EmitterConfig,

  explosion: {
    rate: 0, // Use burst() instead
    lifetime: 0.5,
    positionSpread: new THREE.Vector3(0, 0, 0),
    velocity: new THREE.Vector3(0, 0, 0),
    velocitySpread: new THREE.Vector3(5, 5, 5),
    acceleration: new THREE.Vector3(0, -5, 0),
    size: 0.2,
    sizeSpread: 0.1,
    color: new THREE.Color(0xff8800),
    colorSpread: new THREE.Color(0.2, 0, 0),
    blending: THREE.AdditiveBlending,
  } as EmitterConfig,

  sparkle: {
    rate: 30,
    lifetime: 0.5,
    positionSpread: new THREE.Vector3(0.5, 0.5, 0.5),
    velocity: new THREE.Vector3(0, 0, 0),
    velocitySpread: new THREE.Vector3(1, 1, 1),
    acceleration: new THREE.Vector3(0, 0, 0),
    size: 0.1,
    sizeSpread: 0.05,
    color: new THREE.Color(0xffff00),
    colorSpread: new THREE.Color(0.2, 0.2, 0),
    blending: THREE.AdditiveBlending,
  } as EmitterConfig,
};
```

## Usage Examples

```typescript
// Example 1: Basic particle system
import { ParticleSystem } from './particles/ParticleSystem';
import { ParticleEmitter } from './particles/ParticleEmitter';
import { ParticlePresets } from './particles/ParticlePresets';

const particleSystem = new ParticleSystem({ count: 1000 });
scene.add(particleSystem.getMesh());

const fireEmitter = new ParticleEmitter(particleSystem, ParticlePresets.fire);
fireEmitter.setPosition(new THREE.Vector3(0, 0, 0));

function animate() {
  fireEmitter.update(deltaTime);
  particleSystem.update(deltaTime);
}

// Example 2: Explosion burst
const explosionEmitter = new ParticleEmitter(
  particleSystem,
  ParticlePresets.explosion
);
explosionEmitter.setPosition(explosionPosition);
explosionEmitter.burst(100);

// Example 3: GPU particles
import { GPUParticleSystem } from './particles/GPUParticleSystem';

const gpuParticles = new GPUParticleSystem(10000);
scene.add(gpuParticles.getMesh());

function animate() {
  gpuParticles.update(deltaTime);
}

// Example 4: Dynamic rain
const rainEmitter = new ParticleEmitter(particleSystem, ParticlePresets.rain);

// Follow player
function animate() {
  rainEmitter.setPosition(player.position.clone().add(new THREE.Vector3(0, 10, 0)));
  rainEmitter.update(deltaTime);
  particleSystem.update(deltaTime);
}
```

## Checklist

- [ ] Choose particle count based on device (100-500 mobile, 1000-10000 desktop)
- [ ] Use particle pooling (don't create/destroy)
- [ ] Set up emitter with appropriate rate and lifetime
- [ ] Configure blending mode (Additive for glowing, Normal for solid)
- [ ] Add textures for better visual quality
- [ ] Implement particle culling (don't update off-screen)
- [ ] Test performance on target devices
- [ ] Use GPU particles for large counts (10000+)
- [ ] Add LOD (reduce count at distance)
- [ ] Profile particle system performance

## Common Pitfalls

1. **Too many particles**: Kills framerate
2. **Creating/destroying particles**: Use pooling
3. **No blending**: Particles look flat
4. **depthWrite = true**: Sorting issues with transparent particles
5. **Updating inactive particles**: Wasted CPU
6. **No culling**: Update particles behind camera
7. **Large textures**: Memory waste on particles

## Performance Tips

### Particle Counts
- Mobile low-end: 100-200
- Mobile high-end: 500-1000
- Desktop: 1000-5000
- High-end desktop: 10000+

### Optimization Strategies
- Use `Points` instead of individual meshes
- Pool particles (reuse instead of create/destroy)
- Batch similar particles in one system
- Use GPU particles for counts > 5000
- Implement frustum culling
- Use lower update rates (30Hz instead of 60Hz)
- Disable particles when far from camera
- Use texture atlases for multiple particle types
- Set `depthWrite: false` on material
- Use `AdditiveBlending` for glowing effects

### Mobile Specific
- Cap at 100-500 particles total
- Use simpler shaders (no custom shaders)
- Lower texture resolution (32x32 or 64x64)
- Reduce emission rate
- Shorter lifetime
- Disable particles entirely on very low-end

## Related Skills

- `threejs-texture-management` - Particle textures
- `mobile-performance` - Mobile optimization
- `threejs-material-systems` - Material setup
- `threejs-geometry-management` - BufferGeometry usage


## Skill: `threejs-pbr-materials`
*Source: GameStudio-main*

# Three.js PBR Materials

## When to Use

Use this skill when:
- Creating realistic materials
- Implementing metalness-roughness workflow
- Adding clear coat, transmission, or sheen
- Setting up IBL (Image-Based Lighting)
- Optimizing material rendering
- Creating material libraries

## Core Principles

1. **Physical Accuracy**: Materials behave like real-world materials
2. **Energy Conservation**: Light bounces don't exceed input
3. **IBL Integration**: Use environment maps for realistic lighting
4. **Texture Maps**: Leverage full PBR texture set
5. **Performance Balance**: Quality vs render cost
6. **Material Instancing**: Share materials when possible

## Implementation

### 1. PBR Material Manager

```typescript
// materials/PBRMaterialManager.ts
import * as THREE from 'three';
import { RGBELoader } from 'three/examples/jsm/loaders/RGBELoader';

export interface PBRMaterialConfig {
  color?: THREE.ColorRepresentation;
  metalness?: number;
  roughness?: number;
  map?: THREE.Texture;
  normalMap?: THREE.Texture;
  normalScale?: THREE.Vector2;
  roughnessMap?: THREE.Texture;
  metalnessMap?: THREE.Texture;
  aoMap?: THREE.Texture;
  aoMapIntensity?: number;
  emissive?: THREE.ColorRepresentation;
  emissiveMap?: THREE.Texture;
  emissiveIntensity?: number;
  envMap?: THREE.Texture;
  envMapIntensity?: number;
  clearcoat?: number;
  clearcoatRoughness?: number;
  transmission?: number;
  thickness?: number;
  ior?: number;
}

export class PBRMaterialManager {
  private materials = new Map<string, THREE.MeshStandardMaterial>();
  private envMap: THREE.Texture | null = null;
  private pmremGenerator: THREE.PMREMGenerator;

  constructor(private renderer: THREE.WebGLRenderer) {
    this.pmremGenerator = new THREE.PMREMGenerator(renderer);
  }

  async loadEnvironmentMap(url: string): Promise<THREE.Texture> {
    const loader = new RGBELoader();
    const hdrTexture = await loader.loadAsync(url);

    const envMap = this.pmremGenerator.fromEquirectangular(hdrTexture).texture;
    hdrTexture.dispose();

    this.envMap = envMap;
    return envMap;
  }

  createMaterial(id: string, config: PBRMaterialConfig = {}): THREE.MeshStandardMaterial {
    const material = new THREE.MeshStandardMaterial({
      color: config.color ?? 0xffffff,
      metalness: config.metalness ?? 0,
      roughness: config.roughness ?? 1,
      map: config.map,
      normalMap: config.normalMap,
      normalScale: config.normalScale ?? new THREE.Vector2(1, 1),
      roughnessMap: config.roughnessMap,
      metalnessMap: config.metalnessMap,
      aoMap: config.aoMap,
      aoMapIntensity: config.aoMapIntensity ?? 1,
      emissive: config.emissive ?? 0x000000,
      emissiveMap: config.emissiveMap,
      emissiveIntensity: config.emissiveIntensity ?? 1,
      envMap: config.envMap ?? this.envMap,
      envMapIntensity: config.envMapIntensity ?? 1,
    });

    this.materials.set(id, material);
    return material;
  }

  createPhysicalMaterial(
    id: string,
    config: PBRMaterialConfig = {}
  ): THREE.MeshPhysicalMaterial {
    const material = new THREE.MeshPhysicalMaterial({
      color: config.color ?? 0xffffff,
      metalness: config.metalness ?? 0,
      roughness: config.roughness ?? 1,
      map: config.map,
      normalMap: config.normalMap,
      normalScale: config.normalScale ?? new THREE.Vector2(1, 1),
      roughnessMap: config.roughnessMap,
      metalnessMap: config.metalnessMap,
      aoMap: config.aoMap,
      aoMapIntensity: config.aoMapIntensity ?? 1,
      emissive: config.emissive ?? 0x000000,
      emissiveMap: config.emissiveMap,
      emissiveIntensity: config.emissiveIntensity ?? 1,
      envMap: config.envMap ?? this.envMap,
      envMapIntensity: config.envMapIntensity ?? 1,
      clearcoat: config.clearcoat ?? 0,
      clearcoatRoughness: config.clearcoatRoughness ?? 0,
      transmission: config.transmission ?? 0,
      thickness: config.thickness ?? 0,
      ior: config.ior ?? 1.5,
    });

    return material;
  }

  getMaterial(id: string): THREE.MeshStandardMaterial | undefined {
    return this.materials.get(id);
  }

  setGlobalEnvMap(envMap: THREE.Texture): void {
    this.envMap = envMap;

    this.materials.forEach((material) => {
      material.envMap = envMap;
      material.needsUpdate = true;
    });
  }

  dispose(): void {
    this.materials.forEach((material) => material.dispose());
    this.materials.clear();

    if (this.envMap) {
      this.envMap.dispose();
    }

    this.pmremGenerator.dispose();
  }
}
```

### 2. Material Presets

```typescript
// materials/MaterialPresets.ts
import * as THREE from 'three';
import { PBRMaterialConfig } from './PBRMaterialManager';

export const MaterialPresets = {
  // Metals
  gold: {
    color: 0xffd700,
    metalness: 1,
    roughness: 0.3,
  } as PBRMaterialConfig,

  silver: {
    color: 0xc0c0c0,
    metalness: 1,
    roughness: 0.2,
  } as PBRMaterialConfig,

  copper: {
    color: 0xb87333,
    metalness: 1,
    roughness: 0.4,
  } as PBRMaterialConfig,

  aluminum: {
    color: 0xa8a9ad,
    metalness: 1,
    roughness: 0.5,
  } as PBRMaterialConfig,

  chrome: {
    color: 0xffffff,
    metalness: 1,
    roughness: 0.05,
  } as PBRMaterialConfig,

  // Non-metals
  plastic: {
    color: 0xff0000,
    metalness: 0,
    roughness: 0.5,
  } as PBRMaterialConfig,

  rubber: {
    color: 0x1a1a1a,
    metalness: 0,
    roughness: 0.9,
  } as PBRMaterialConfig,

  wood: {
    color: 0x8b4513,
    metalness: 0,
    roughness: 0.8,
  } as PBRMaterialConfig,

  ceramic: {
    color: 0xffffff,
    metalness: 0,
    roughness: 0.3,
  } as PBRMaterialConfig,

  glass: {
    color: 0xffffff,
    metalness: 0,
    roughness: 0,
    transmission: 1,
    thickness: 0.5,
    ior: 1.5,
  } as PBRMaterialConfig,

  water: {
    color: 0x0077be,
    metalness: 0,
    roughness: 0.1,
    transmission: 0.9,
    thickness: 0.1,
    ior: 1.333,
  } as PBRMaterialConfig,

  // Special
  carPaint: {
    color: 0xff0000,
    metalness: 0.9,
    roughness: 0.2,
    clearcoat: 1,
    clearcoatRoughness: 0.1,
  } as PBRMaterialConfig,

  skin: {
    color: 0xffdbac,
    metalness: 0,
    roughness: 0.6,
  } as PBRMaterialConfig,

  fabric: {
    color: 0x4169e1,
    metalness: 0,
    roughness: 0.9,
  } as PBRMaterialConfig,
};
```

### 3. Texture Loader for PBR

```typescript
// materials/PBRTextureLoader.ts
import * as THREE from 'three';

export interface PBRTextureSet {
  albedo?: THREE.Texture;
  normal?: THREE.Texture;
  roughness?: THREE.Texture;
  metalness?: THREE.Texture;
  ao?: THREE.Texture;
  emissive?: THREE.Texture;
  height?: THREE.Texture;
}

export class PBRTextureLoader {
  private textureLoader = new THREE.TextureLoader();
  private loadedSets = new Map<string, PBRTextureSet>();

  async loadTextureSet(
    basePath: string,
    fileNames: {
      albedo?: string;
      normal?: string;
      roughness?: string;
      metalness?: string;
      ao?: string;
      emissive?: string;
      height?: string;
    }
  ): Promise<PBRTextureSet> {
    const promises: Promise<THREE.Texture | undefined>[] = [];
    const keys: (keyof PBRTextureSet)[] = [];

    for (const [key, fileName] of Object.entries(fileNames)) {
      if (fileName) {
        keys.push(key as keyof PBRTextureSet);
        promises.push(
          this.textureLoader.loadAsync(`${basePath}/${fileName}`).catch(() => undefined)
        );
      }
    }

    const textures = await Promise.all(promises);

    const textureSet: PBRTextureSet = {};

    textures.forEach((texture, index) => {
      if (texture) {
        const key = keys[index];

        // Configure texture
        texture.wrapS = THREE.RepeatWrapping;
        texture.wrapT = THREE.RepeatWrapping;

        // Color space: sRGB for color maps, linear (default) for data maps
        if (key === 'albedo' || key === 'emissive') {
          texture.colorSpace = THREE.SRGBColorSpace;
        }
        // normal/roughness/metalness/ao/height are data maps:
        // leave colorSpace at its default (NoColorSpace / linear)

        textureSet[key] = texture;
      }
    });

    this.loadedSets.set(basePath, textureSet);
    return textureSet;
  }

  getTextureSet(basePath: string): PBRTextureSet | undefined {
    return this.loadedSets.get(basePath);
  }

  dispose(): void {
    this.loadedSets.forEach((set) => {
      Object.values(set).forEach((texture) => texture?.dispose());
    });
    this.loadedSets.clear();
  }
}
```

### 4. Material Variant System

```typescript
// materials/MaterialVariantSystem.ts
import * as THREE from 'three';

export interface MaterialVariant {
  name: string;
  properties: {
    color?: THREE.ColorRepresentation;
    metalness?: number;
    roughness?: number;
    emissive?: THREE.ColorRepresentation;
    emissiveIntensity?: number;
    [key: string]: any;
  };
}

export class MaterialVariantSystem {
  private baseMaterials = new Map<string, THREE.Material>();
  private variants = new Map<string, MaterialVariant[]>();

  registerBaseMaterial(id: string, material: THREE.Material): void {
    this.baseMaterials.set(id, material);
  }

  addVariant(baseMaterialId: string, variant: MaterialVariant): void {
    if (!this.variants.has(baseMaterialId)) {
      this.variants.set(baseMaterialId, []);
    }

    this.variants.get(baseMaterialId)!.push(variant);
  }

  createVariant(baseMaterialId: string, variantName: string): THREE.Material | null {
    const baseMaterial = this.baseMaterials.get(baseMaterialId);
    if (!baseMaterial) return null;

    const variants = this.variants.get(baseMaterialId);
    if (!variants) return null;

    const variant = variants.find((v) => v.name === variantName);
    if (!variant) return null;

    // Clone base material
    const variantMaterial = baseMaterial.clone();

    // Apply variant properties
    Object.entries(variant.properties).forEach(([key, value]) => {
      if (key in variantMaterial) {
        (variantMaterial as any)[key] = value;
      }
    });

    variantMaterial.needsUpdate = true;

    return variantMaterial;
  }

  getVariantNames(baseMaterialId: string): string[] {
    const variants = this.variants.get(baseMaterialId);
    return variants ? variants.map((v) => v.name) : [];
  }
}
```

### 5. Material Property Animator

```typescript
// materials/MaterialAnimator.ts
import * as THREE from 'three';

export interface MaterialAnimation {
  property: string;
  from: any;
  to: any;
  duration: number;
  easing?: (t: number) => number;
}

export class MaterialAnimator {
  private animations = new Map<THREE.Material, MaterialAnimation[]>();
  private timers = new Map<THREE.Material, number>();

  addAnimation(material: THREE.Material, animation: MaterialAnimation): void {
    if (!this.animations.has(material)) {
      this.animations.set(material, []);
      this.timers.set(material, 0);
    }

    this.animations.get(material)!.push(animation);
  }

  update(deltaTime: number): void {
    this.animations.forEach((animations, material) => {
      let timer = this.timers.get(material)!;
      timer += deltaTime;

      animations.forEach((anim) => {
        const t = Math.min(timer / anim.duration, 1);
        const easedT = anim.easing ? anim.easing(t) : t;

        // Interpolate based on type
        if (typeof anim.from === 'number') {
          (material as any)[anim.property] = THREE.MathUtils.lerp(
            anim.from,
            anim.to,
            easedT
          );
        } else if (anim.from instanceof THREE.Color) {
          (material as any)[anim.property] = new THREE.Color().lerpColors(
            anim.from,
            anim.to,
            easedT
          );
        } else if (anim.from instanceof THREE.Vector3) {
          (material as any)[anim.property] = new THREE.Vector3().lerpVectors(
            anim.from,
            anim.to,
            easedT
          );
        }

        material.needsUpdate = true;
      });

      if (timer >= Math.max(...animations.map((a) => a.duration))) {
        this.animations.delete(material);
        this.timers.delete(material);
      } else {
        this.timers.set(material, timer);
      }
    });
  }

  clear(material: THREE.Material): void {
    this.animations.delete(material);
    this.timers.delete(material);
  }
}
```

## Usage Examples

```typescript
// Example 1: Basic PBR material
import { PBRMaterialManager } from './materials/PBRMaterialManager';
import { MaterialPresets } from './materials/MaterialPresets';

const materialManager = new PBRMaterialManager(renderer);

// Load environment map
await materialManager.loadEnvironmentMap('/textures/env.hdr');

// Create gold material
const goldMaterial = materialManager.createMaterial('gold', MaterialPresets.gold);

// Apply to mesh
mesh.material = goldMaterial;

// Example 2: PBR with textures
import { PBRTextureLoader } from './materials/PBRTextureLoader';

const textureLoader = new PBRTextureLoader();

const textures = await textureLoader.loadTextureSet('/textures/wood', {
  albedo: 'albedo.jpg',
  normal: 'normal.jpg',
  roughness: 'roughness.jpg',
  ao: 'ao.jpg',
});

const woodMaterial = materialManager.createMaterial('wood', {
  map: textures.albedo,
  normalMap: textures.normal,
  roughnessMap: textures.roughness,
  aoMap: textures.ao,
  metalness: 0,
});

// Example 3: Glass with transmission
const glassMaterial = materialManager.createPhysicalMaterial('glass', {
  color: 0xffffff,
  metalness: 0,
  roughness: 0,
  transmission: 1,
  thickness: 0.5,
  ior: 1.5,
});

// Example 4: Car paint with clear coat
const carPaintMaterial = materialManager.createPhysicalMaterial('carPaint', {
  color: 0xff0000,
  metalness: 0.9,
  roughness: 0.2,
  clearcoat: 1,
  clearcoatRoughness: 0.1,
});

// Example 5: Material variants
import { MaterialVariantSystem } from './materials/MaterialVariantSystem';

const variantSystem = new MaterialVariantSystem();
variantSystem.registerBaseMaterial('plastic', plasticBaseMaterial);

variantSystem.addVariant('plastic', {
  name: 'red',
  properties: { color: 0xff0000 },
});

variantSystem.addVariant('plastic', {
  name: 'blue',
  properties: { color: 0x0000ff },
});

const redPlastic = variantSystem.createVariant('plastic', 'red');

// Example 6: Material animation
import { MaterialAnimator } from './materials/MaterialAnimator';

const animator = new MaterialAnimator();

animator.addAnimation(material, {
  property: 'emissiveIntensity',
  from: 0,
  to: 1,
  duration: 2,
  easing: (t) => t * t, // Ease in quad
});

function animate() {
  animator.update(deltaTime);
}
```

## Checklist

- [ ] Install HDR loader for environment maps
- [ ] Load environment map (.hdr or .exr)
- [ ] Set up PMREMGenerator for env map processing
- [ ] Create PBR materials with metalness/roughness
- [ ] Load full PBR texture set (albedo, normal, roughness, metalness, AO)
- [ ] Configure texture encoding (sRGB for color, linear for data)
- [ ] Set envMapIntensity appropriately
- [ ] Use MeshPhysicalMaterial for advanced effects (transmission, clear coat)
- [ ] Test materials under different lighting conditions
- [ ] Optimize material count (share when possible)
- [ ] Set up proper tone mapping on renderer

## Common Pitfalls

1. **Wrong texture encoding**: Colors look washed out or too dark
2. **No environment map**: Materials look flat
3. **Wrong metalness values**: Non-metals with metalness > 0
4. **Too many unique materials**: Performance issues
5. **Not setting IOR**: Glass/water looks wrong
6. **Forgetting aoMapIntensity**: AO has no effect
7. **sRGB on normal maps**: Incorrect normals

## Performance Tips

### Material Optimization
- Share materials between objects when possible
- Use texture atlases to reduce material count
- Limit unique material count (<50 on mobile, <200 on desktop)
- Use simpler materials for distant objects
- Disable features you don't need (clearcoat, transmission)

### Texture Optimization
- Compress textures (KTX2, Basis)
- Use appropriate resolution (512-2048px)
- Combine maps when possible (roughness + metalness in one texture)
- Use lower resolution for AO and roughness
- Mipmap important textures

### Environment Map
- Use compressed HDR formats
- Lower resolution for mobile (512-1024px)
- Prefilter environment map offline when possible
- Share one environment map across scene

### Material Types (performance order)
1. MeshBasicMaterial (fastest, no lighting)
2. MeshLambertMaterial (simple diffuse)
3. MeshPhongMaterial (specular highlights)
4. MeshStandardMaterial (PBR, good balance)
5. MeshPhysicalMaterial (full PBR, most features, slowest)

## Related Skills

- `threejs-texture-management` - Texture loading and compression
- `threejs-lighting` - Lighting setup for PBR
- `threejs-material-systems` - General material management
- `mobile-performance` - Mobile optimization

## References

- Three.js PBR Materials: https://threejs.org/docs/#api/en/materials/MeshStandardMaterial
- PBR Theory: https://learnopengl.com/PBR/Theory
- Metalness/Roughness Workflow: https://marmoset.co/posts/basic-theory-of-physically-based-rendering/


## Skill: `threejs-performance-profiling`
*Source: GameStudio-main*

# Three.js Performance Profiling

## When to Use

Use this skill when:
- Diagnosing performance issues
- Optimizing for target framerate (30/60 FPS)
- Identifying bottlenecks (CPU vs GPU)
- Monitoring memory usage
- Analyzing draw calls and vertex counts
- Profiling on mobile devices

## Core Principles

1. **Measure First**: Profile before optimizing
2. **Target Metrics**: Set clear performance goals
3. **Bottleneck Identification**: CPU vs GPU bound
4. **Continuous Monitoring**: Track performance over time
5. **Device Testing**: Profile on target devices
6. **Frame Budget**: 16ms for 60fps, 33ms for 30fps

## Implementation

### 1. Performance Monitor

```typescript
// profiling/PerformanceMonitor.ts
import * as THREE from 'three';

export interface PerformanceMetrics {
  fps: number;
  frameTime: number;
  drawCalls: number;
  triangles: number;
  points: number;
  lines: number;
  textures: number;
  geometries: number;
  programs: number;
  memoryUsed?: number;
}

export class PerformanceMonitor {
  private renderer: THREE.WebGLRenderer;
  private lastTime = performance.now();
  private frames = 0;
  private fpsUpdateInterval = 1000; // Update every 1 second

  public metrics: PerformanceMetrics = {
    fps: 60,
    frameTime: 16,
    drawCalls: 0,
    triangles: 0,
    points: 0,
    lines: 0,
    textures: 0,
    geometries: 0,
    programs: 0,
  };

  constructor(renderer: THREE.WebGLRenderer) {
    this.renderer = renderer;
  }

  update(): void {
    this.frames++;
    const currentTime = performance.now();
    const delta = currentTime - this.lastTime;

    if (delta >= this.fpsUpdateInterval) {
      this.metrics.fps = Math.round((this.frames * 1000) / delta);
      this.metrics.frameTime = delta / this.frames;

      this.frames = 0;
      this.lastTime = currentTime;
    }

    // Renderer info
    const info = this.renderer.info;

    this.metrics.drawCalls = info.render.calls;
    this.metrics.triangles = info.render.triangles;
    this.metrics.points = info.render.points;
    this.metrics.lines = info.render.lines;

    this.metrics.textures = info.memory.textures;
    this.metrics.geometries = info.memory.geometries;

    this.metrics.programs = info.programs?.length ?? 0;

    // Memory (if available)
    if ('memory' in performance) {
      const memory = (performance as any).memory;
      this.metrics.memoryUsed = memory.usedJSHeapSize / 1048576; // MB
    }
  }

  getMetrics(): PerformanceMetrics {
    return { ...this.metrics };
  }

  reset(): void {
    this.renderer.info.reset();
  }
}
```

### 2. Performance HUD

```typescript
// profiling/PerformanceHUD.ts
import { PerformanceMonitor } from './PerformanceMonitor';

export class PerformanceHUD {
  private monitor: PerformanceMonitor;
  private container: HTMLDivElement;
  private updateInterval = 100; // Update UI every 100ms
  private lastUpdate = 0;

  constructor(monitor: PerformanceMonitor) {
    this.monitor = monitor;

    // Create HUD container
    this.container = document.createElement('div');
    this.container.style.cssText = `
      position: fixed;
      top: 10px;
      right: 10px;
      background: rgba(0, 0, 0, 0.8);
      color: #fff;
      font-family: monospace;
      font-size: 12px;
      padding: 10px;
      border-radius: 5px;
      z-index: 10000;
      pointer-events: none;
      min-width: 200px;
    `;

    document.body.appendChild(this.container);
  }

  update(): void {
    const now = performance.now();
    if (now - this.lastUpdate < this.updateInterval) return;

    this.lastUpdate = now;

    const metrics = this.monitor.getMetrics();

    const fpsColor = metrics.fps >= 55 ? '#0f0' : metrics.fps >= 30 ? '#ff0' : '#f00';

    this.container.innerHTML = `
      <div style="margin-bottom: 5px; font-weight: bold; color: ${fpsColor}">
        FPS: ${metrics.fps}
      </div>
      <div>Frame Time: ${metrics.frameTime.toFixed(2)}ms</div>
      <div>Draw Calls: ${metrics.drawCalls}</div>
      <div>Triangles: ${metrics.triangles.toLocaleString()}</div>
      ${metrics.points > 0 ? `<div>Points: ${metrics.points.toLocaleString()}</div>` : ''}
      ${metrics.lines > 0 ? `<div>Lines: ${metrics.lines.toLocaleString()}</div>` : ''}
      <div style="margin-top: 5px; border-top: 1px solid #444; padding-top: 5px">
        Textures: ${metrics.textures}
      </div>
      <div>Geometries: ${metrics.geometries}</div>
      <div>Programs: ${metrics.programs}</div>
      ${
        metrics.memoryUsed !== undefined
          ? `<div style="margin-top: 5px; border-top: 1px solid #444; padding-top: 5px">
        Memory: ${metrics.memoryUsed.toFixed(0)}MB
      </div>`
          : ''
      }
    `;
  }

  show(): void {
    this.container.style.display = 'block';
  }

  hide(): void {
    this.container.style.display = 'none';
  }

  destroy(): void {
    document.body.removeChild(this.container);
  }
}
```

### 3. Frame Time Graph

```typescript
// profiling/FrameTimeGraph.ts
export class FrameTimeGraph {
  private canvas: HTMLCanvasElement;
  private ctx: CanvasRenderingContext2D;
  private frameTimes: number[] = [];
  private maxSamples = 100;
  private width = 300;
  private height = 100;

  constructor() {
    this.canvas = document.createElement('canvas');
    this.canvas.width = this.width;
    this.canvas.height = this.height;
    this.canvas.style.cssText = `
      position: fixed;
      bottom: 10px;
      right: 10px;
      background: rgba(0, 0, 0, 0.8);
      border: 1px solid #444;
      border-radius: 5px;
      z-index: 10000;
      pointer-events: none;
    `;

    this.ctx = this.canvas.getContext('2d')!;

    document.body.appendChild(this.canvas);
  }

  addSample(frameTime: number): void {
    this.frameTimes.push(frameTime);

    if (this.frameTimes.length > this.maxSamples) {
      this.frameTimes.shift();
    }

    this.draw();
  }

  private draw(): void {
    const ctx = this.ctx;

    // Clear
    ctx.clearRect(0, 0, this.width, this.height);

    if (this.frameTimes.length === 0) return;

    // Draw grid lines
    ctx.strokeStyle = '#333';
    ctx.lineWidth = 1;

    // 60 FPS line (16.67ms)
    const fps60Y = this.height - (16.67 / 50) * this.height;
    ctx.beginPath();
    ctx.moveTo(0, fps60Y);
    ctx.lineTo(this.width, fps60Y);
    ctx.stroke();

    // 30 FPS line (33.33ms)
    const fps30Y = this.height - (33.33 / 50) * this.height;
    ctx.beginPath();
    ctx.moveTo(0, fps30Y);
    ctx.lineTo(this.width, fps30Y);
    ctx.stroke();

    // Draw frame times
    const barWidth = this.width / this.maxSamples;

    this.frameTimes.forEach((time, i) => {
      const x = i * barWidth;
      const barHeight = Math.min((time / 50) * this.height, this.height);
      const y = this.height - barHeight;

      // Color based on performance
      if (time < 16.67) {
        ctx.fillStyle = '#0f0'; // Green: 60+ FPS
      } else if (time < 33.33) {
        ctx.fillStyle = '#ff0'; // Yellow: 30-60 FPS
      } else {
        ctx.fillStyle = '#f00'; // Red: <30 FPS
      }

      ctx.fillRect(x, y, barWidth - 1, barHeight);
    });

    // Draw labels
    ctx.fillStyle = '#fff';
    ctx.font = '10px monospace';
    ctx.fillText('60 FPS', 5, fps60Y - 2);
    ctx.fillText('30 FPS', 5, fps30Y - 2);
  }

  show(): void {
    this.canvas.style.display = 'block';
  }

  hide(): void {
    this.canvas.style.display = 'none';
  }

  destroy(): void {
    document.body.removeChild(this.canvas);
  }
}
```

### 4. Draw Call Analyzer

```typescript
// profiling/DrawCallAnalyzer.ts
import * as THREE from 'three';

export interface DrawCallReport {
  totalCalls: number;
  callsByMaterial: Map<string, number>;
  callsByGeometry: Map<string, number>;
  suggestions: string[];
}

export class DrawCallAnalyzer {
  private scene: THREE.Scene;

  constructor(scene: THREE.Scene) {
    this.scene = scene;
  }

  analyze(): DrawCallReport {
    const callsByMaterial = new Map<string, number>();
    const callsByGeometry = new Map<string, number>();
    const suggestions: string[] = [];

    let totalCalls = 0;
    let instancedMeshCount = 0;
    let regularMeshCount = 0;

    this.scene.traverse((object) => {
      if (object instanceof THREE.Mesh) {
        totalCalls++;

        // Material tracking
        const materialKey = object.material.uuid;
        callsByMaterial.set(materialKey, (callsByMaterial.get(materialKey) || 0) + 1);

        // Geometry tracking
        const geometryKey = object.geometry.uuid;
        callsByGeometry.set(geometryKey, (callsByGeometry.get(geometryKey) || 0) + 1);

        if (object instanceof THREE.InstancedMesh) {
          instancedMeshCount++;
        } else {
          regularMeshCount++;
        }
      }
    });

    // Generate suggestions
    if (totalCalls > 100) {
      suggestions.push(
        `High draw call count (${totalCalls}). Consider instancing or batching.`
      );
    }

    callsByGeometry.forEach((count, geometryKey) => {
      if (count > 10) {
        suggestions.push(
          `Geometry ${geometryKey.slice(0, 8)} used ${count} times. Consider using InstancedMesh.`
        );
      }
    });

    callsByMaterial.forEach((count, materialKey) => {
      if (count > 20) {
        suggestions.push(
          `Material ${materialKey.slice(0, 8)} used ${count} times. Meshes may be over-split.`
        );
      }
    });

    if (regularMeshCount > 50 && instancedMeshCount === 0) {
      suggestions.push(
        'No instanced meshes found. Consider using InstancedMesh for repeated objects.'
      );
    }

    return {
      totalCalls,
      callsByMaterial,
      callsByGeometry,
      suggestions,
    };
  }

  printReport(): void {
    const report = this.analyze();

    console.group('Draw Call Analysis');
    console.log(`Total Draw Calls: ${report.totalCalls}`);

    console.groupCollapsed('Calls by Material');
    report.callsByMaterial.forEach((count, materialKey) => {
      console.log(`${materialKey.slice(0, 8)}: ${count} calls`);
    });
    console.groupEnd();

    console.groupCollapsed('Calls by Geometry');
    report.callsByGeometry.forEach((count, geometryKey) => {
      console.log(`${geometryKey.slice(0, 8)}: ${count} meshes`);
    });
    console.groupEnd();

    if (report.suggestions.length > 0) {
      console.group('Suggestions');
      report.suggestions.forEach((suggestion) => console.warn(suggestion));
      console.groupEnd();
    }

    console.groupEnd();
  }
}
```

### 5. Memory Profiler

```typescript
// profiling/MemoryProfiler.ts
import * as THREE from 'three';

export interface MemoryReport {
  textures: {
    count: number;
    totalSize: number; // Bytes
    largest: { size: number; width: number; height: number } | null;
  };
  geometries: {
    count: number;
    totalVertices: number;
    totalIndices: number;
  };
  materials: {
    count: number;
  };
  jsHeap?: {
    used: number; // MB
    total: number; // MB
    limit: number; // MB
  };
}

export class MemoryProfiler {
  private scene: THREE.Scene;
  private renderer: THREE.WebGLRenderer;

  constructor(scene: THREE.Scene, renderer: THREE.WebGLRenderer) {
    this.scene = scene;
    this.renderer = renderer;
  }

  analyze(): MemoryReport {
    const textures: THREE.Texture[] = [];
    const geometries: THREE.BufferGeometry[] = [];
    const materials: THREE.Material[] = [];

    this.scene.traverse((object) => {
      if (object instanceof THREE.Mesh) {
        if (!geometries.includes(object.geometry)) {
          geometries.push(object.geometry);
        }

        const material = Array.isArray(object.material)
          ? object.material
          : [object.material];

        material.forEach((mat) => {
          if (!materials.includes(mat)) {
            materials.push(mat);

            // Collect textures
            Object.values(mat).forEach((value) => {
              if (value instanceof THREE.Texture && !textures.includes(value)) {
                textures.push(value);
              }
            });
          }
        });
      }
    });

    // Texture analysis
    let totalTextureSize = 0;
    let largestTexture: { size: number; width: number; height: number } | null = null;

    textures.forEach((texture) => {
      const image = texture.image;
      if (image && image.width && image.height) {
        const bytesPerPixel = 4; // RGBA
        const size = image.width * image.height * bytesPerPixel;
        totalTextureSize += size;

        if (!largestTexture || size > largestTexture.size) {
          largestTexture = { size, width: image.width, height: image.height };
        }
      }
    });

    // Geometry analysis
    let totalVertices = 0;
    let totalIndices = 0;

    geometries.forEach((geometry) => {
      const positions = geometry.attributes.position;
      if (positions) {
        totalVertices += positions.count;
      }

      const index = geometry.index;
      if (index) {
        totalIndices += index.count;
      }
    });

    // JS Heap (if available)
    let jsHeap: MemoryReport['jsHeap'];

    if ('memory' in performance) {
      const memory = (performance as any).memory;
      jsHeap = {
        used: memory.usedJSHeapSize / 1048576,
        total: memory.totalJSHeapSize / 1048576,
        limit: memory.jsHeapSizeLimit / 1048576,
      };
    }

    return {
      textures: {
        count: textures.length,
        totalSize: totalTextureSize,
        largest: largestTexture,
      },
      geometries: {
        count: geometries.length,
        totalVertices,
        totalIndices,
      },
      materials: {
        count: materials.length,
      },
      jsHeap,
    };
  }

  printReport(): void {
    const report = this.analyze();

    console.group('Memory Profiling');

    console.group('Textures');
    console.log(`Count: ${report.textures.count}`);
    console.log(
      `Total Size: ${(report.textures.totalSize / 1048576).toFixed(2)} MB`
    );
    if (report.textures.largest) {
      console.log(
        `Largest: ${report.textures.largest.width}x${report.textures.largest.height} (${(report.textures.largest.size / 1048576).toFixed(2)} MB)`
      );
    }
    console.groupEnd();

    console.group('Geometries');
    console.log(`Count: ${report.geometries.count}`);
    console.log(`Total Vertices: ${report.geometries.totalVertices.toLocaleString()}`);
    console.log(`Total Indices: ${report.geometries.totalIndices.toLocaleString()}`);
    console.groupEnd();

    console.group('Materials');
    console.log(`Count: ${report.materials.count}`);
    console.groupEnd();

    if (report.jsHeap) {
      console.group('JavaScript Heap');
      console.log(`Used: ${report.jsHeap.used.toFixed(0)} MB`);
      console.log(`Total: ${report.jsHeap.total.toFixed(0)} MB`);
      console.log(`Limit: ${report.jsHeap.limit.toFixed(0)} MB`);
      console.log(
        `Usage: ${((report.jsHeap.used / report.jsHeap.limit) * 100).toFixed(1)}%`
      );
      console.groupEnd();
    }

    console.groupEnd();
  }
}
```

## Usage Examples

```typescript
// Example 1: Basic performance monitoring
import { PerformanceMonitor } from './profiling/PerformanceMonitor';
import { PerformanceHUD } from './profiling/PerformanceHUD';

const perfMonitor = new PerformanceMonitor(renderer);
const perfHUD = new PerformanceHUD(perfMonitor);

function animate() {
  perfMonitor.update();
  perfHUD.update();

  renderer.render(scene, camera);
}

// Example 2: Frame time graph
import { FrameTimeGraph } from './profiling/FrameTimeGraph';

const frameGraph = new FrameTimeGraph();

let lastFrameTime = performance.now();

function animate() {
  const currentTime = performance.now();
  const frameTime = currentTime - lastFrameTime;
  lastFrameTime = currentTime;

  frameGraph.addSample(frameTime);

  renderer.render(scene, camera);
}

// Example 3: Draw call analysis
import { DrawCallAnalyzer } from './profiling/DrawCallAnalyzer';

const analyzer = new DrawCallAnalyzer(scene);
analyzer.printReport();

// Example 4: Memory profiling
import { MemoryProfiler } from './profiling/MemoryProfiler';

const memoryProfiler = new MemoryProfiler(scene, renderer);
memoryProfiler.printReport();

// Example 5: Conditional quality adjustment
const perfMonitor = new PerformanceMonitor(renderer);

setInterval(() => {
  const metrics = perfMonitor.getMetrics();

  if (metrics.fps < 30) {
    // Reduce quality
    renderer.setPixelRatio(1);
    shadowManager.setQuality('low');
  } else if (metrics.fps > 55) {
    // Increase quality
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    shadowManager.setQuality('medium');
  }
}, 5000);
```

## Checklist

- [ ] Set up performance monitor
- [ ] Add HUD for real-time metrics
- [ ] Profile draw calls
- [ ] Analyze memory usage
- [ ] Track FPS over time
- [ ] Test on target devices
- [ ] Identify bottlenecks (CPU vs GPU)
- [ ] Set performance budget (30fps or 60fps)
- [ ] Implement adaptive quality
- [ ] Profile before and after optimizations

## Common Pitfalls

1. **Optimizing without profiling**: Wasted effort
2. **Only testing on high-end**: Misses performance issues
3. **Ignoring memory**: Crashes on mobile
4. **No performance budget**: Unclear goals
5. **Not testing on real devices**: Desktop != Mobile
6. **Profiling in dev mode**: Different from production
7. **Single frame profiling**: Need sustained performance

## Performance Tips

### Profiling Best Practices
- Profile on target devices (not just dev machine)
- Test in production build (dev builds are slower)
- Profile over time (not just single frames)
- Use Chrome DevTools Performance tab
- Monitor memory over long sessions
- Test worst-case scenarios (many objects, particles, etc.)

### Metrics to Track
- **FPS**: Target 60fps (desktop), 30fps (mobile)
- **Frame Time**: <16ms (60fps), <33ms (30fps)
- **Draw Calls**: <100 (mobile), <500 (desktop)
- **Triangles**: <100k (mobile), <1M (desktop)
- **Textures**: <100MB total
- **Memory**: <500MB (mobile), <2GB (desktop)

### Bottleneck Identification
- **CPU Bound**: High draw calls, complex logic
  - Reduce draw calls
  - Optimize update loops
  - Use instancing
- **GPU Bound**: High poly count, complex shaders
  - Reduce polygons
  - Simplify shaders
  - Lower resolution
- **Memory Bound**: Large textures, many geometries
  - Compress textures
  - Share geometries
  - Dispose unused resources

### Tools
- Chrome DevTools Performance tab
- Three.js Stats.js
- renderer.info object
- Spector.js (WebGL debugging)
- GPU profilers (browser specific)

## Related Skills

- `threejs-scene-setup` - Renderer setup
- `mobile-performance` - Mobile optimization
- `r3f-performance` - React optimization
- `threejs-geometry-management` - Geometry optimization
- `threejs-best-practices` - General optimization and production patterns


## Skill: `threejs-postprocessing`
*Source: GameStudio-main*

# Three.js Post-Processing

## Quick Start

```javascript
import * as THREE from "three";
import { EffectComposer } from "three/addons/postprocessing/EffectComposer.js";
import { RenderPass } from "three/addons/postprocessing/RenderPass.js";
import { UnrealBloomPass } from "three/addons/postprocessing/UnrealBloomPass.js";

// Setup composer
const composer = new EffectComposer(renderer);

// Render scene
const renderPass = new RenderPass(scene, camera);
composer.addPass(renderPass);

// Add bloom
const bloomPass = new UnrealBloomPass(
  new THREE.Vector2(window.innerWidth, window.innerHeight),
  1.5, // strength
  0.4, // radius
  0.85, // threshold
);
composer.addPass(bloomPass);

// Animation loop - use composer instead of renderer
function animate() {
  requestAnimationFrame(animate);
  composer.render(); // NOT renderer.render()
}
```

## EffectComposer Setup

```javascript
import { EffectComposer } from "three/addons/postprocessing/EffectComposer.js";
import { RenderPass } from "three/addons/postprocessing/RenderPass.js";

const composer = new EffectComposer(renderer);

// First pass: render scene
const renderPass = new RenderPass(scene, camera);
composer.addPass(renderPass);

// Add more passes...
composer.addPass(effectPass);

// Last pass should render to screen
effectPass.renderToScreen = true; // Default for last pass

// Handle resize
function onResize() {
  const width = window.innerWidth;
  const height = window.innerHeight;

  camera.aspect = width / height;
  camera.updateProjectionMatrix();

  renderer.setSize(width, height);
  composer.setSize(width, height);
}
```

## Common Effects

### Bloom (Glow)

```javascript
import { UnrealBloomPass } from "three/addons/postprocessing/UnrealBloomPass.js";

const bloomPass = new UnrealBloomPass(
  new THREE.Vector2(window.innerWidth, window.innerHeight),
  1.5, // strength - intensity of glow
  0.4, // radius - spread of glow
  0.85, // threshold - brightness threshold
);

composer.addPass(bloomPass);

// Adjust at runtime
bloomPass.strength = 2.0;
bloomPass.threshold = 0.5;
bloomPass.radius = 0.8;
```

### Selective Bloom

Apply bloom only to specific objects.

```javascript
import { UnrealBloomPass } from "three/addons/postprocessing/UnrealBloomPass.js";
import { ShaderPass } from "three/addons/postprocessing/ShaderPass.js";

// Layer setup
const BLOOM_LAYER = 1;
const bloomLayer = new THREE.Layers();
bloomLayer.set(BLOOM_LAYER);

// Mark objects to bloom
glowingMesh.layers.enable(BLOOM_LAYER);

// Dark material for non-blooming objects
const darkMaterial = new THREE.MeshBasicMaterial({ color: 0x000000 });
const materials = {};

function darkenNonBloomed(obj) {
  if (obj.isMesh && !bloomLayer.test(obj.layers)) {
    materials[obj.uuid] = obj.material;
    obj.material = darkMaterial;
  }
}

function restoreMaterial(obj) {
  if (materials[obj.uuid]) {
    obj.material = materials[obj.uuid];
    delete materials[obj.uuid];
  }
}

// Custom render loop
function render() {
  // Render bloom pass
  scene.traverse(darkenNonBloomed);
  composer.render();
  scene.traverse(restoreMaterial);

  // Render final scene over bloom
  renderer.render(scene, camera);
}
```

### FXAA (Anti-Aliasing)

```javascript
import { ShaderPass } from "three/addons/postprocessing/ShaderPass.js";
import { FXAAShader } from "three/addons/shaders/FXAAShader.js";

const fxaaPass = new ShaderPass(FXAAShader);
fxaaPass.material.uniforms["resolution"].value.set(
  1 / window.innerWidth,
  1 / window.innerHeight,
);

composer.addPass(fxaaPass);

// Update on resize
function onResize() {
  fxaaPass.material.uniforms["resolution"].value.set(
    1 / window.innerWidth,
    1 / window.innerHeight,
  );
}
```

### SMAA (Better Anti-Aliasing)

```javascript
import { SMAAPass } from "three/addons/postprocessing/SMAAPass.js";

const smaaPass = new SMAAPass(
  window.innerWidth * renderer.getPixelRatio(),
  window.innerHeight * renderer.getPixelRatio(),
);

composer.addPass(smaaPass);
```

### SSAO (Ambient Occlusion)

```javascript
import { SSAOPass } from "three/addons/postprocessing/SSAOPass.js";

const ssaoPass = new SSAOPass(
  scene,
  camera,
  window.innerWidth,
  window.innerHeight,
);
ssaoPass.kernelRadius = 16;
ssaoPass.minDistance = 0.005;
ssaoPass.maxDistance = 0.1;

composer.addPass(ssaoPass);

// Output modes
ssaoPass.output = SSAOPass.OUTPUT.Default;
// SSAOPass.OUTPUT.Default - Final composited output
// SSAOPass.OUTPUT.SSAO - Just the AO
// SSAOPass.OUTPUT.Blur - Blurred AO
// SSAOPass.OUTPUT.Depth - Depth buffer
// SSAOPass.OUTPUT.Normal - Normal buffer
```

### Depth of Field (DOF)

```javascript
import { BokehPass } from "three/addons/postprocessing/BokehPass.js";

const bokehPass = new BokehPass(scene, camera, {
  focus: 10.0, // Focus distance
  aperture: 0.025, // Aperture (smaller = more DOF)
  maxblur: 0.01, // Max blur amount
});

composer.addPass(bokehPass);

// Update focus dynamically
bokehPass.uniforms["focus"].value = distanceToTarget;
```

### Film Grain

```javascript
import { FilmPass } from "three/addons/postprocessing/FilmPass.js";

const filmPass = new FilmPass(
  0.35, // noise intensity
  0.5, // scanline intensity
  648, // scanline count
  false, // grayscale
);

composer.addPass(filmPass);
```

### Vignette

```javascript
import { ShaderPass } from "three/addons/postprocessing/ShaderPass.js";
import { VignetteShader } from "three/addons/shaders/VignetteShader.js";

const vignettePass = new ShaderPass(VignetteShader);
vignettePass.uniforms["offset"].value = 1.0; // Vignette size
vignettePass.uniforms["darkness"].value = 1.0; // Vignette intensity

composer.addPass(vignettePass);
```

### Color Correction

```javascript
import { ShaderPass } from "three/addons/postprocessing/ShaderPass.js";
import { ColorCorrectionShader } from "three/addons/shaders/ColorCorrectionShader.js";

const colorPass = new ShaderPass(ColorCorrectionShader);
colorPass.uniforms["powRGB"].value = new THREE.Vector3(1.2, 1.2, 1.2); // Power
colorPass.uniforms["mulRGB"].value = new THREE.Vector3(1.0, 1.0, 1.0); // Multiply

composer.addPass(colorPass);
```

### Gamma Correction

```javascript
import { GammaCorrectionShader } from "three/addons/shaders/GammaCorrectionShader.js";

const gammaPass = new ShaderPass(GammaCorrectionShader);
composer.addPass(gammaPass);
```

### Pixelation

```javascript
import { RenderPixelatedPass } from "three/addons/postprocessing/RenderPixelatedPass.js";

const pixelPass = new RenderPixelatedPass(6, scene, camera); // 6 = pixel size

composer.addPass(pixelPass);
```

### Glitch Effect

```javascript
import { GlitchPass } from "three/addons/postprocessing/GlitchPass.js";

const glitchPass = new GlitchPass();
glitchPass.goWild = false; // Continuous glitching

composer.addPass(glitchPass);
```

### Halftone

```javascript
import { HalftonePass } from "three/addons/postprocessing/HalftonePass.js";

const halftonePass = new HalftonePass(window.innerWidth, window.innerHeight, {
  shape: 1, // 1 = dot, 2 = ellipse, 3 = line, 4 = square
  radius: 4, // Dot size
  rotateR: Math.PI / 12,
  rotateB: (Math.PI / 12) * 2,
  rotateG: (Math.PI / 12) * 3,
  scatter: 0,
  blending: 1,
  blendingMode: 1,
  greyscale: false,
});

composer.addPass(halftonePass);
```

### Outline

```javascript
import { OutlinePass } from "three/addons/postprocessing/OutlinePass.js";

const outlinePass = new OutlinePass(
  new THREE.Vector2(window.innerWidth, window.innerHeight),
  scene,
  camera,
);

outlinePass.edgeStrength = 3;
outlinePass.edgeGlow = 0;
outlinePass.edgeThickness = 1;
outlinePass.pulsePeriod = 0;
outlinePass.visibleEdgeColor.set(0xffffff);
outlinePass.hiddenEdgeColor.set(0x190a05);

// Select objects to outline
outlinePass.selectedObjects = [mesh1, mesh2];

composer.addPass(outlinePass);
```

## Custom ShaderPass

Create your own post-processing effects.

```javascript
import { ShaderPass } from "three/addons/postprocessing/ShaderPass.js";

const CustomShader = {
  uniforms: {
    tDiffuse: { value: null }, // Required: input texture
    time: { value: 0 },
    intensity: { value: 1.0 },
  },
  vertexShader: `
    varying vec2 vUv;

    void main() {
      vUv = uv;
      gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
    }
  `,
  fragmentShader: `
    uniform sampler2D tDiffuse;
    uniform float time;
    uniform float intensity;
    varying vec2 vUv;

    void main() {
      vec2 uv = vUv;

      // Wave distortion
      uv.x += sin(uv.y * 10.0 + time) * 0.01 * intensity;

      vec4 color = texture2D(tDiffuse, uv);
      gl_FragColor = color;
    }
  `,
};

const customPass = new ShaderPass(CustomShader);
composer.addPass(customPass);

// Update in animation loop
customPass.uniforms.time.value = clock.getElapsedTime();
```

### Invert Colors Shader

```javascript
const InvertShader = {
  uniforms: {
    tDiffuse: { value: null },
  },
  vertexShader: `
    varying vec2 vUv;
    void main() {
      vUv = uv;
      gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
    }
  `,
  fragmentShader: `
    uniform sampler2D tDiffuse;
    varying vec2 vUv;

    void main() {
      vec4 color = texture2D(tDiffuse, vUv);
      gl_FragColor = vec4(1.0 - color.rgb, color.a);
    }
  `,
};
```

### Chromatic Aberration

```javascript
const ChromaticAberrationShader = {
  uniforms: {
    tDiffuse: { value: null },
    amount: { value: 0.005 },
  },
  vertexShader: `
    varying vec2 vUv;
    void main() {
      vUv = uv;
      gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
    }
  `,
  fragmentShader: `
    uniform sampler2D tDiffuse;
    uniform float amount;
    varying vec2 vUv;

    void main() {
      vec2 dir = vUv - 0.5;
      float dist = length(dir);

      float r = texture2D(tDiffuse, vUv - dir * amount * dist).r;
      float g = texture2D(tDiffuse, vUv).g;
      float b = texture2D(tDiffuse, vUv + dir * amount * dist).b;

      gl_FragColor = vec4(r, g, b, 1.0);
    }
  `,
};
```

## Combining Multiple Effects

```javascript
import { EffectComposer } from "three/addons/postprocessing/EffectComposer.js";
import { RenderPass } from "three/addons/postprocessing/RenderPass.js";
import { UnrealBloomPass } from "three/addons/postprocessing/UnrealBloomPass.js";
import { ShaderPass } from "three/addons/postprocessing/ShaderPass.js";
import { FXAAShader } from "three/addons/shaders/FXAAShader.js";
import { VignetteShader } from "three/addons/shaders/VignetteShader.js";
import { GammaCorrectionShader } from "three/addons/shaders/GammaCorrectionShader.js";

const composer = new EffectComposer(renderer);

// 1. Render scene
composer.addPass(new RenderPass(scene, camera));

// 2. Bloom
const bloomPass = new UnrealBloomPass(
  new THREE.Vector2(window.innerWidth, window.innerHeight),
  0.5,
  0.4,
  0.85,
);
composer.addPass(bloomPass);

// 3. Vignette
const vignettePass = new ShaderPass(VignetteShader);
vignettePass.uniforms["offset"].value = 0.95;
vignettePass.uniforms["darkness"].value = 1.0;
composer.addPass(vignettePass);

// 4. Gamma correction
composer.addPass(new ShaderPass(GammaCorrectionShader));

// 5. Anti-aliasing (always last before output)
const fxaaPass = new ShaderPass(FXAAShader);
fxaaPass.uniforms["resolution"].value.set(
  1 / window.innerWidth,
  1 / window.innerHeight,
);
composer.addPass(fxaaPass);
```

## Render to Texture

```javascript
// Create render target
const renderTarget = new THREE.WebGLRenderTarget(512, 512);

// Render scene to target
renderer.setRenderTarget(renderTarget);
renderer.render(scene, camera);
renderer.setRenderTarget(null);

// Use texture
const texture = renderTarget.texture;
otherMaterial.map = texture;
```

## Multi-Pass Rendering

```javascript
// Multiple composers for different scenes/layers
const bgComposer = new EffectComposer(renderer);
bgComposer.addPass(new RenderPass(bgScene, camera));

const fgComposer = new EffectComposer(renderer);
fgComposer.addPass(new RenderPass(fgScene, camera));
fgComposer.addPass(bloomPass);

// Combine in render loop
function animate() {
  // Render background without clearing
  renderer.autoClear = false;
  renderer.clear();

  bgComposer.render();

  // Render foreground over it
  renderer.clearDepth();
  fgComposer.render();
}
```

## WebGPU Post-Processing (Three.js r150+)

```javascript
import { postProcessing } from "three/addons/nodes/Nodes.js";
import { pass, bloom, dof } from "three/addons/nodes/Nodes.js";

// Using node-based system
const scenePass = pass(scene, camera);
const bloomNode = bloom(scenePass, 0.5, 0.4, 0.85);

const postProcessing = new THREE.PostProcessing(renderer);
postProcessing.outputNode = bloomNode;

// Render
function animate() {
  postProcessing.render();
}
```

## Performance Tips

1. **Limit passes**: Each pass adds a full-screen render
2. **Lower resolution**: Use smaller render targets for blur passes
3. **Disable unused effects**: Toggle passes on/off
4. **Use FXAA over MSAA**: Less expensive anti-aliasing
5. **Profile with DevTools**: Check GPU usage

```javascript
// Disable pass
bloomPass.enabled = false;

// Reduce bloom resolution
const bloomPass = new UnrealBloomPass(
  new THREE.Vector2(window.innerWidth / 2, window.innerHeight / 2),
  strength,
  radius,
  threshold,
);

// Only apply effects in high-performance scenarios
const isMobile = /iPhone|iPad|Android/i.test(navigator.userAgent);
if (!isMobile) {
  composer.addPass(expensivePass);
}
```

## Handle Resize

```javascript
function onWindowResize() {
  const width = window.innerWidth;
  const height = window.innerHeight;
  const pixelRatio = renderer.getPixelRatio();

  camera.aspect = width / height;
  camera.updateProjectionMatrix();

  renderer.setSize(width, height);
  composer.setSize(width, height);

  // Update pass-specific resolutions
  if (fxaaPass) {
    fxaaPass.material.uniforms["resolution"].value.set(
      1 / (width * pixelRatio),
      1 / (height * pixelRatio),
    );
  }

  if (bloomPass) {
    bloomPass.resolution.set(width, height);
  }
}

window.addEventListener("resize", onWindowResize);
```

## See Also

- `threejs-shaders` - Custom shader development
- `threejs-texture-management` - Render targets
- `threejs-scene-setup` - Renderer setup


## Skill: `threejs-raycasting`
*Source: GameStudio-main*

# Three.js Raycasting and Interaction

## When to Use

Use this skill when:
- Implementing mouse/touch object picking
- Detecting clicks on 3D objects
- Creating interactive UI in 3D space
- Performing collision/intersection tests
- Implementing drag-and-drop mechanics

## Core Principles

1. **Raycaster Reuse**: Create once, reuse for all casts
2. **Layer Filtering**: Use layers to limit raycast targets
3. **Recursive vs Non-recursive**: Choose based on scene depth
4. **Touch Normalization**: Convert touch to NDC coordinates
5. **Performance**: Limit raycast frequency and targets

## Implementation

### 1. Basic Raycaster

```typescript
import * as THREE from 'three';

export class RaycastManager {
  private raycaster = new THREE.Raycaster();
  private pointer = new THREE.Vector2();
  private camera: THREE.Camera;
  private domElement: HTMLElement;

  constructor(camera: THREE.Camera, domElement: HTMLElement) {
    this.camera = camera;
    this.domElement = domElement;
  }

  /**
   * Update pointer from mouse event
   */
  updatePointerFromMouse(event: MouseEvent): void {
    const rect = this.domElement.getBoundingClientRect();

    this.pointer.x = ((event.clientX - rect.left) / rect.width) * 2 - 1;
    this.pointer.y = -((event.clientY - rect.top) / rect.height) * 2 + 1;
  }

  /**
   * Update pointer from touch event
   */
  updatePointerFromTouch(event: TouchEvent): void {
    if (event.touches.length === 0) return;

    const rect = this.domElement.getBoundingClientRect();
    const touch = event.touches[0];

    this.pointer.x = ((touch.clientX - rect.left) / rect.width) * 2 - 1;
    this.pointer.y = -((touch.clientY - rect.top) / rect.height) * 2 + 1;
  }

  /**
   * Cast ray and return intersections
   */
  cast(
    objects: THREE.Object3D[],
    recursive: boolean = true
  ): THREE.Intersection[] {
    this.raycaster.setFromCamera(this.pointer, this.camera);
    return this.raycaster.intersectObjects(objects, recursive);
  }

  /**
   * Get first intersection
   */
  castFirst(
    objects: THREE.Object3D[],
    recursive: boolean = true
  ): THREE.Intersection | null {
    const intersections = this.cast(objects, recursive);
    return intersections.length > 0 ? intersections[0] : null;
  }

  /**
   * Cast ray from world position and direction
   */
  castFromRay(
    origin: THREE.Vector3,
    direction: THREE.Vector3,
    objects: THREE.Object3D[],
    recursive: boolean = true
  ): THREE.Intersection[] {
    this.raycaster.set(origin, direction.normalize());
    return this.raycaster.intersectObjects(objects, recursive);
  }

  /**
   * Set raycast layers
   */
  setLayers(layers: number[]): void {
    this.raycaster.layers.disableAll();
    layers.forEach(layer => this.raycaster.layers.enable(layer));
  }

  /**
   * Set raycast distance limit
   */
  setNearFar(near: number, far: number): void {
    this.raycaster.near = near;
    this.raycaster.far = far;
  }

  getRaycaster(): THREE.Raycaster {
    return this.raycaster;
  }
}
```

### 2. Click Handler

```typescript
export interface ClickableObject {
  object: THREE.Object3D;
  onClick: (intersection: THREE.Intersection) => void;
  onHover?: (intersection: THREE.Intersection) => void;
  onHoverEnd?: () => void;
}

export class ClickHandler {
  private raycastManager: RaycastManager;
  private clickables: ClickableObject[] = [];
  private hoveredObject: ClickableObject | null = null;
  private isDragging = false;
  private dragThreshold = 5;
  private mouseDownPos = new THREE.Vector2();

  constructor(
    camera: THREE.Camera,
    domElement: HTMLElement
  ) {
    this.raycastManager = new RaycastManager(camera, domElement);
    this.setupEventListeners(domElement);
  }

  private setupEventListeners(domElement: HTMLElement): void {
    domElement.addEventListener('mousedown', this.onMouseDown);
    domElement.addEventListener('mousemove', this.onMouseMove);
    domElement.addEventListener('mouseup', this.onMouseUp);
    domElement.addEventListener('touchstart', this.onTouchStart);
    domElement.addEventListener('touchmove', this.onTouchMove);
    domElement.addEventListener('touchend', this.onTouchEnd);
  }

  private onMouseDown = (event: MouseEvent): void => {
    this.isDragging = false;
    this.mouseDownPos.set(event.clientX, event.clientY);
  };

  private onMouseMove = (event: MouseEvent): void => {
    const dist = new THREE.Vector2(event.clientX, event.clientY)
      .sub(this.mouseDownPos)
      .length();

    if (dist > this.dragThreshold) {
      this.isDragging = true;
    }

    this.raycastManager.updatePointerFromMouse(event);
    this.updateHover();
  };

  private onMouseUp = (event: MouseEvent): void => {
    if (this.isDragging) {
      this.isDragging = false;
      return;
    }

    this.raycastManager.updatePointerFromMouse(event);
    this.handleClick();
  };

  private onTouchStart = (event: TouchEvent): void => {
    if (event.touches.length === 1) {
      this.isDragging = false;
      const touch = event.touches[0];
      this.mouseDownPos.set(touch.clientX, touch.clientY);
    }
  };

  private onTouchMove = (event: TouchEvent): void => {
    if (event.touches.length === 1) {
      const touch = event.touches[0];
      const dist = new THREE.Vector2(touch.clientX, touch.clientY)
        .sub(this.mouseDownPos)
        .length();

      if (dist > this.dragThreshold) {
        this.isDragging = true;
      }
    }
  };

  private onTouchEnd = (event: TouchEvent): void => {
    if (this.isDragging) {
      this.isDragging = false;
      return;
    }

    if (event.changedTouches.length > 0) {
      this.raycastManager.updatePointerFromTouch(event);
      this.handleClick();
    }
  };

  private handleClick(): void {
    const objects = this.clickables.map(c => c.object);
    const intersection = this.raycastManager.castFirst(objects, true);

    if (intersection) {
      const clickable = this.clickables.find(c =>
        this.isChildOf(intersection.object, c.object)
      );

      if (clickable) {
        clickable.onClick(intersection);
      }
    }
  }

  private updateHover(): void {
    const objects = this.clickables.map(c => c.object);
    const intersection = this.raycastManager.castFirst(objects, true);

    if (intersection) {
      const clickable = this.clickables.find(c =>
        this.isChildOf(intersection.object, c.object)
      );

      if (clickable !== this.hoveredObject) {
        if (this.hoveredObject?.onHoverEnd) {
          this.hoveredObject.onHoverEnd();
        }

        this.hoveredObject = clickable || null;

        if (clickable?.onHover) {
          clickable.onHover(intersection);
        }
      }
    } else {
      if (this.hoveredObject?.onHoverEnd) {
        this.hoveredObject.onHoverEnd();
      }
      this.hoveredObject = null;
    }
  }

  private isChildOf(child: THREE.Object3D, parent: THREE.Object3D): boolean {
    if (child === parent) return true;
    if (!child.parent) return false;
    return this.isChildOf(child.parent, parent);
  }

  addClickable(clickable: ClickableObject): void {
    this.clickables.push(clickable);
  }

  removeClickable(object: THREE.Object3D): void {
    this.clickables = this.clickables.filter(c => c.object !== object);
  }

  dispose(): void {
    const domElement = this.raycastManager['domElement'];
    domElement.removeEventListener('mousedown', this.onMouseDown);
    domElement.removeEventListener('mousemove', this.onMouseMove);
    domElement.removeEventListener('mouseup', this.onMouseUp);
    domElement.removeEventListener('touchstart', this.onTouchStart);
    domElement.removeEventListener('touchmove', this.onTouchMove);
    domElement.removeEventListener('touchend', this.onTouchEnd);
  }
}
```

### 3. Drag and Drop

```typescript
export class DragDropManager {
  private raycastManager: RaycastManager;
  private dragPlane = new THREE.Plane();
  private offset = new THREE.Vector3();
  private intersection = new THREE.Vector3();
  private draggingObject: THREE.Object3D | null = null;
  private draggables = new Set<THREE.Object3D>();

  constructor(camera: THREE.Camera, domElement: HTMLElement) {
    this.raycastManager = new RaycastManager(camera, domElement);
    this.setupEventListeners(domElement);
  }

  private setupEventListeners(domElement: HTMLElement): void {
    domElement.addEventListener('mousedown', this.onMouseDown);
    domElement.addEventListener('mousemove', this.onMouseMove);
    domElement.addEventListener('mouseup', this.onMouseUp);
    domElement.addEventListener('touchstart', this.onTouchStart);
    domElement.addEventListener('touchmove', this.onTouchMove);
    domElement.addEventListener('touchend', this.onTouchEnd);
  }

  private onMouseDown = (event: MouseEvent): void => {
    this.raycastManager.updatePointerFromMouse(event);
    this.startDrag();
  };

  private onMouseMove = (event: MouseEvent): void => {
    this.raycastManager.updatePointerFromMouse(event);
    this.updateDrag();
  };

  private onMouseUp = (): void => {
    this.endDrag();
  };

  private onTouchStart = (event: TouchEvent): void => {
    event.preventDefault();
    this.raycastManager.updatePointerFromTouch(event);
    this.startDrag();
  };

  private onTouchMove = (event: TouchEvent): void => {
    event.preventDefault();
    this.raycastManager.updatePointerFromTouch(event);
    this.updateDrag();
  };

  private onTouchEnd = (): void => {
    this.endDrag();
  };

  private startDrag(): void {
    const objects = Array.from(this.draggables);
    const intersection = this.raycastManager.castFirst(objects, false);

    if (intersection) {
      this.draggingObject = intersection.object;

      // Set drag plane perpendicular to camera
      const camera = this.raycastManager['camera'];
      const normal = new THREE.Vector3();
      camera.getWorldDirection(normal);
      this.dragPlane.setFromNormalAndCoplanarPoint(
        normal,
        intersection.point
      );

      // Calculate offset
      this.offset.copy(intersection.point).sub(this.draggingObject.position);
    }
  }

  private updateDrag(): void {
    if (!this.draggingObject) return;

    const raycaster = this.raycastManager.getRaycaster();

    if (raycaster.ray.intersectPlane(this.dragPlane, this.intersection)) {
      this.draggingObject.position.copy(this.intersection).sub(this.offset);
    }
  }

  private endDrag(): void {
    this.draggingObject = null;
  }

  addDraggable(object: THREE.Object3D): void {
    this.draggables.add(object);
  }

  removeDraggable(object: THREE.Object3D): void {
    this.draggables.delete(object);
  }

  dispose(): void {
    const domElement = this.raycastManager['domElement'];
    domElement.removeEventListener('mousedown', this.onMouseDown);
    domElement.removeEventListener('mousemove', this.onMouseMove);
    domElement.removeEventListener('mouseup', this.onMouseUp);
    domElement.removeEventListener('touchstart', this.onTouchStart);
    domElement.removeEventListener('touchmove', this.onTouchMove);
    domElement.removeEventListener('touchend', this.onTouchEnd);
  }
}
```

## Usage Examples

```typescript
// Basic raycasting
const raycastManager = new RaycastManager(camera, renderer.domElement);

canvas.addEventListener('click', (event) => {
  raycastManager.updatePointerFromMouse(event);
  const intersections = raycastManager.cast([mesh1, mesh2, mesh3]);

  if (intersections.length > 0) {
    console.log('Clicked:', intersections[0].object.name);
  }
});

// Click handling
const clickHandler = new ClickHandler(camera, renderer.domElement);

clickHandler.addClickable({
  object: playerMesh,
  onClick: (intersection) => {
    console.log('Player clicked at:', intersection.point);
  },
  onHover: () => {
    playerMesh.material.emissive.set(0x444444);
  },
  onHoverEnd: () => {
    playerMesh.material.emissive.set(0x000000);
  },
});

// Drag and drop
const dragDropManager = new DragDropManager(camera, renderer.domElement);
dragDropManager.addDraggable(box);

// Cleanup
clickHandler.dispose();
dragDropManager.dispose();
```

## Checklist

- [ ] Reuse raycaster instance
- [ ] Normalize pointer coordinates to NDC (-1 to 1)
- [ ] Use layers to filter raycast targets
- [ ] Limit raycast to visible objects only
- [ ] Use non-recursive raycast when possible
- [ ] Implement drag threshold for click vs drag
- [ ] Handle both mouse and touch events
- [ ] Dispose event listeners on cleanup
- [ ] Use object pools for large scenes
- [ ] Set near/far limits on raycaster

## Common Pitfalls

1. **Not normalizing coordinates**: Raycasts miss targets
2. **Raycasting every frame**: Performance issues
3. **Not checking recursive flag**: Misses nested objects
4. **Forgetting touch events**: No mobile support
5. **Not removing event listeners**: Memory leaks
6. **Raycasting invisible objects**: Wasted performance

## Performance Tips

- Only raycast on click/touch, not every frame
- Use layers to limit raycast targets (10-100x faster)
- Set `recursive: false` for flat scene graphs
- Use spatial partitioning for large scenes
- Implement object culling before raycasting
- Cache raycast results when objects are static
- Use coarse then fine raycasting for precision

## Related Skills

- `threejs-scene-setup` - Scene structure for raycasting
- `touch-input-handling` - Touch gesture support
- `input-system` - Unified input abstraction
- `ui-system` - In-game UI interaction


## Skill: `threejs-scene-setup`
*Source: awesome-gamedev-agent-skills-main*

# three.js scene setup

Builds the base every three.js game needs: module loading, the scene, camera and renderer,
one render loop, resize handling, and a resolution budget. Patterns target **r188**. Read
the installed `three` version first; addons, defaults and deprecations move every release.

## When to use

- Bootstrapping a three.js scene, fixing a black or blank canvas, making the canvas
  responsive, setting up the loop, adding `OrbitControls`, or choosing between
  `WebGLRenderer` and `WebGPURenderer`.
- `package.json` depends on `three`, or code does `import * as THREE from 'three'`.
- Not for models and animation (`threejs-gltf-loading`), surface look, lights and shadows
  (`threejs-materials-lighting`), or React Three Fiber (`@react-three/fiber`) components,
  whose `<Canvas>` owns the renderer and loop. For 2D, use `pixijs-rendering` or Phaser.

## Workflow

1. **Read `three` from `package.json` or the import map.** An existing project keeps its
   release unless the user asks to upgrade. Then read the Migration Guide and check the peer
   range of every package built on three (see [Version notes](#version-notes)).
2. **Resolve `three` and `three/addons/`** with a bundler or an import map; addons live under
   `three/addons/...`.
3. **Create the scene, camera and renderer**, with the camera moved back from the origin and
   the pixel ratio capped (Pattern 2).
4. **Prove the pipeline with an unlit mesh first** (`MeshNormalMaterial`). Only then switch
   to lit materials and add lights.
5. **Drive everything from `renderer.setAnimationLoop`** with a `Timer` and a clamped delta.
   Keep game state in plain objects and copy it onto meshes each frame. Meshes then stay a
   view, and state can be saved and tested without a GPU.
6. **Handle resize** (aspect, projection matrix, renderer size) and add `OrbitControls`
   while developing.
7. **Verify** with [Verify](#verify).

## Patterns

### 1. Import map (no bundler)

```html
<canvas id="c"></canvas>
<script type="importmap">
{
  "imports": {
    "three": "https://cdn.jsdelivr.net/npm/three@0.188.0/build/three.module.js",
    "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.188.0/examples/jsm/"
  }
}
</script>
<script type="module" src="./main.js"></script>
```

With Vite or webpack, `npm i three` and the same imports resolve without a map. To self-host,
copy the whole `build/` folder: `three.module.js` imports `three.core.js`, and since r188
`three.webgpu.js` and `three.tsl.js` import `three.nodes.js`.

### 2. Scene, camera and renderer

```js
import * as THREE from 'three';

const canvas = document.querySelector('#c');
const renderer = new THREE.WebGLRenderer({ canvas, antialias: true });
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 1.5)); // starting budget; profile on target hardware
renderer.setSize(window.innerWidth, window.innerHeight);

const scene = new THREE.Scene();
scene.background = new THREE.Color(0x101018);

const camera = new THREE.PerspectiveCamera(60, window.innerWidth / window.innerHeight, 0.1, 100);
camera.position.set(3, 2, 5);
camera.lookAt(0, 0, 0);

const cube = new THREE.Mesh(new THREE.BoxGeometry(1, 1, 1), new THREE.MeshNormalMaterial());
scene.add(cube);

Object.assign(window, { renderer, scene }); // for the smoke check and console debugging
```

### 3. Render loop with Timer

```js
const timer = new THREE.Timer();        // replaces the deprecated THREE.Clock (r183+)
timer.connect(document);                // optional: no huge delta after a hidden tab

renderer.setAnimationLoop(() => {
  timer.update();                      // use performance.now(), like visibility reset
  const dt = Math.min(Math.max(timer.getDelta(), 0), 0.1); // seconds; bound stalls and negative deltas
  cube.rotation.x += dt;                // frame-rate independent
  cube.rotation.y += dt * 0.7;
  renderer.render(scene, camera);
});
// renderer.setAnimationLoop(null); // stop the loop
// timer.dispose();                 // remove visibility listener when tearing down
```

Call `update()` with no argument when the timer is connected. Visibility reset samples
`performance.now()`, so passing the loop's timestamp can produce a negative delta right after
a hidden tab returns. The clamp also protects a fixed-step accumulator; the 0.1 s upper bound
drops time after a stall on purpose, so tune it to the game's catch-up policy.

### 4. Resize

```js
window.addEventListener('resize', () => {
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix();      // required after changing aspect
  renderer.setSize(window.innerWidth, window.innerHeight);
});
```

### 5. OrbitControls

```js
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';

const controls = new OrbitControls(camera, renderer.domElement);
controls.enableDamping = true;
// In the loop, before render: controls.update(); (required every frame with damping)
```

### 6. WebGPURenderer, only when needed

Stay on `WebGLRenderer` by default. Switch when the project needs TSL node materials or
compute shaders; `WebGPURenderer` falls back to a WebGL 2 backend where WebGPU is missing.

```js
// Official WebGPU examples map both "three" and "three/webgpu" to
// build/three.webgpu.js, plus "three/tsl" to build/three.tsl.js.
import * as THREE from 'three/webgpu';

const renderer = new THREE.WebGPURenderer({ antialias: true });
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 1.5)); // starting budget; profile on target hardware
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);
await renderer.init();                  // required before direct render()/compute()

renderer.setAnimationLoop(() => renderer.render(scene, camera));
```

Scenes, cameras, most addons and the built-in `Mesh*Material`s carry over, except
`MeshDepthMaterial` and `MeshDistanceMaterial`. Custom GLSL (`ShaderMaterial`,
`RawShaderMaterial`, `onBeforeCompile`) and `EffectComposer` passes do not: port them to TSL
and `RenderPipeline` (`PostProcessing` before r183), or stay on `WebGLRenderer`.

## Verify

1. `npm run build` (or `npx tsc --noEmit` with `@types/three` matching the `three` version)
   passes.
2. Using `WebGLRenderer` in Pattern 2, run `node smoke.mjs <url>` against the dev server
   after `npm i -D playwright` and `npx playwright install chromium`. Use a disposable
   session for context loss. Without a browser driver, run the available build and logic
   checks and identify the unverified rendering steps.

```js
import { chromium } from 'playwright';

const browser = await chromium.launch({ channel: process.env.PLAYTEST_CHANNEL });
const errors = [];
try {
  const page = await browser.newPage();
  page.on('pageerror', e => errors.push(e.message));
  page.on('console', m => { if (m.type() === 'error') errors.push(m.text()); });
  await page.goto(process.argv[2]);
  async function checkFrame(path) {
    await page.waitForFunction(() => {
      const r = window.renderer;
      return r?.info.render.calls > 0 && r.domElement.width && r.domElement.height;
    }, null, { timeout: 15000 });
    const first = await page.evaluate(() => window.renderer.info.render.frame);
    await page.waitForFunction(frame => {
      const stats = window.renderer.info.render;
      return stats.frame > frame && stats.calls > 0;
    }, first, { timeout: 5000 });
    await page.screenshot({ path });
  }
  await checkFrame('smoke.png');
  await page.evaluate(async () => {
    const r = window.renderer;
    const ext = r.getContext().getExtension('WEBGL_lose_context');
    if (!ext) throw new Error('Cannot test restore on this backend');
    function once(name) {
      return new Promise((resolve, reject) => {
        const timer = setTimeout(() => reject(new Error('Missing ' + name)), 5000);
        r.domElement.addEventListener(name, () => {
          clearTimeout(timer);
          resolve();
        }, { once: true });
      });
    }
    const lost = once('webglcontextlost');
    ext.loseContext();
    await lost;
    const restored = once('webglcontextrestored');
    // Leave the loss handler before asking the browser to restore.
    setTimeout(() => ext.restoreContext(), 0);
    await restored;
  });
  await checkFrame('smoke-restored.png');
  console.log(JSON.stringify({ errors }, null, 2));
  if (errors.length) process.exitCode = 1;
} catch (error) {
  console.error(errors); // include the original page error even on a wait timeout
  throw error;
} finally {
  await browser.close();
}
```

Inspect both screenshots. The second should still show the scene. An advancing frame
counter and nonzero draw calls do not prove that textures and effects survived.
This test expects continuous WebGL animation. For render-on-demand scenes, explicitly
request a frame after restoration. WebGPU needs a separate device-loss check.

## Gotchas

- **`Failed to resolve module specifier "three"`** → no import map or bundler. Map both
  `"three"` and `"three/addons/"`; the addons entry must end with `/`.
- **Black canvas, no errors** → the camera sits inside or behind the object, or a lit
  material has no light. Move the camera back and test with `MeshNormalMaterial`.
- **Stretched view after resize** → the renderer was resized but `camera.aspect` and
  `updateProjectionMatrix()` were not updated.
- **Slow or hot on HiDPI and phones** → a pixel ratio of 2 draws four times the pixels of 1,
  so a cap of 2 does nothing on a 2× screen. Start at 1.25 to 1.5 and offer a resolution
  setting; adaptive resolution is in the reference.
- **Simulation freezes after the tab returns** → in r186 to r188 a loop timestamp passed to
  `timer.update(time)` can precede the visibility reset and give a negative delta. Call
  `update()` with no argument and clamp as in Pattern 3.
- **`THREE.Clock: This module has been deprecated`** → since r183; use `THREE.Timer`.
- **Old tutorials use `<script src="three.min.js">` or `examples/js/...`** → `examples/js` was
  removed in r148 and `build/three.min.js` in r161. Use modules and an import map.
- **OrbitControls feel dead** → with `enableDamping` on, `controls.update()` must run every
  frame.
- **Canvas goes black after a GPU reset or many tabs** → the WebGL context was lost.
  `WebGLRenderer` handles `webglcontextlost` and rebuilds its own state on restore; code that
  keeps raw GL objects or skips the loop while lost does not recover. Test with
  the `WEBGL_lose_context` extension as in Verify.
- **`.render() called before the backend is initialized`** (WebGPURenderer) → `await
  renderer.init()` before a direct `render()`/`compute()`, or render only from
  `setAnimationLoop`, which initialises first.
- **`Material "ShaderMaterial" is not compatible`, or `onBeforeCompile` is ignored**
  (WebGPURenderer) → it renders node materials only. Port the effect to TSL or stay on
  `WebGLRenderer`.

## References

- Read [`references/scene-graph.md`](references/scene-graph.md) for coordinate conventions,
  parenting with `Group`, `OrthographicCamera` for 2.5D, disposing geometries, materials and
  textures between levels, stopping the loop, render-on-demand, and adaptive resolution.

## Related skills

- `web-game-playtest`: exercise controls and inspect screenshots of local builds.
- `threejs-materials-lighting`: lights, shadows, PBR and environment maps.
- `threejs-gltf-loading`: loading models and playing their animations.
- `camera-systems`: follow, orbit and first-person camera design.
- `fps-shooter`: a 3D genre that builds on these skills.

## Version notes

Last verified: 2026-12-27 against three r188 (npm `three@0.188.0`, published 2026-12-21;
`@types/three@0.188.0`). WebGPU ran on a software adapter and on its WebGL 2 fallback, not on a
real GPU.

- `Timer.update()` is unchanged from r186 to r188, so the negative-delta note holds.
- Packages checked with r188 on 2026-12-27: `@react-three/fiber` 9.8.2 with
  `@react-three/drei` 10.7.9 installs and a small scene renders. `postprocessing` 6.39.6, which
  `@react-three/postprocessing` 3.2.2 needs, requires three below 0.188, so npm refuses the
  install; keep those projects on r187 until it allows r188.
- r188 removed several addons (the list is in `threejs-materials-lighting`) and changed how
  ambient and hemisphere lights look.
- The r188 WebGPU examples still map `three` and `three/webgpu` to `build/three.webgpu.js`.
- Sources: [r188 release notes](https://github.com/mrdoob/three.js/releases/tag/r188),
  [Migration Guide](https://github.com/mrdoob/three.js/wiki/Migration-Guide),
  [r188 Timer.js](https://github.com/mrdoob/three.js/blob/r188/src/core/Timer.js),
  [r188 responsive rendering manual](https://github.com/mrdoob/three.js/blob/r188/manual/pages/responsive.html),
  [WebGLRenderer.js context handling](https://github.com/mrdoob/three.js/blob/r188/src/renderers/WebGLRenderer.js).


## Skill: `threejs-shaders`
*Source: GameStudio-main*

# Three.js Shaders

## Quick Start

```javascript
import * as THREE from "three";

const material = new THREE.ShaderMaterial({
  uniforms: {
    time: { value: 0 },
    color: { value: new THREE.Color(0xff0000) },
  },
  vertexShader: `
    void main() {
      gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
    }
  `,
  fragmentShader: `
    uniform vec3 color;

    void main() {
      gl_FragColor = vec4(color, 1.0);
    }
  `,
});

// Update in animation loop
material.uniforms.time.value = clock.getElapsedTime();
```

## ShaderMaterial vs RawShaderMaterial

### ShaderMaterial

Three.js provides built-in uniforms and attributes.

```javascript
const material = new THREE.ShaderMaterial({
  vertexShader: `
    // Built-in uniforms available:
    // uniform mat4 modelMatrix;
    // uniform mat4 modelViewMatrix;
    // uniform mat4 projectionMatrix;
    // uniform mat4 viewMatrix;
    // uniform mat3 normalMatrix;
    // uniform vec3 cameraPosition;

    // Built-in attributes available:
    // attribute vec3 position;
    // attribute vec3 normal;
    // attribute vec2 uv;

    void main() {
      gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
    }
  `,
  fragmentShader: `
    void main() {
      gl_FragColor = vec4(1.0, 0.0, 0.0, 1.0);
    }
  `,
});
```

### RawShaderMaterial

Full control - you define everything.

```javascript
const material = new THREE.RawShaderMaterial({
  uniforms: {
    projectionMatrix: { value: camera.projectionMatrix },
    modelViewMatrix: { value: new THREE.Matrix4() },
  },
  vertexShader: `
    precision highp float;

    attribute vec3 position;
    uniform mat4 projectionMatrix;
    uniform mat4 modelViewMatrix;

    void main() {
      gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
    }
  `,
  fragmentShader: `
    precision highp float;

    void main() {
      gl_FragColor = vec4(1.0, 0.0, 0.0, 1.0);
    }
  `,
});
```

## Uniforms

### Uniform Types

```javascript
const material = new THREE.ShaderMaterial({
  uniforms: {
    // Numbers
    floatValue: { value: 1.5 },
    intValue: { value: 1 },

    // Vectors
    vec2Value: { value: new THREE.Vector2(1, 2) },
    vec3Value: { value: new THREE.Vector3(1, 2, 3) },
    vec4Value: { value: new THREE.Vector4(1, 2, 3, 4) },

    // Colors (converted to vec3)
    colorValue: { value: new THREE.Color(0xff0000) },

    // Matrices
    mat3Value: { value: new THREE.Matrix3() },
    mat4Value: { value: new THREE.Matrix4() },

    // Textures
    textureValue: { value: texture },
    cubeTextureValue: { value: cubeTexture },

    // Arrays
    floatArray: { value: [1.0, 2.0, 3.0] },
    vec3Array: {
      value: [new THREE.Vector3(1, 0, 0), new THREE.Vector3(0, 1, 0)],
    },
  },
});
```

### GLSL Declarations

```glsl
// In shader
uniform float floatValue;
uniform int intValue;
uniform vec2 vec2Value;
uniform vec3 vec3Value;
uniform vec3 colorValue;    // Color becomes vec3
uniform vec4 vec4Value;
uniform mat3 mat3Value;
uniform mat4 mat4Value;
uniform sampler2D textureValue;
uniform samplerCube cubeTextureValue;
uniform float floatArray[3];
uniform vec3 vec3Array[2];
```

### Updating Uniforms

```javascript
// Direct assignment
material.uniforms.time.value = clock.getElapsedTime();

// Vector/Color updates
material.uniforms.position.value.set(x, y, z);
material.uniforms.color.value.setHSL(hue, 1, 0.5);

// Matrix updates
material.uniforms.matrix.value.copy(mesh.matrixWorld);
```

## Varyings

Pass data from vertex to fragment shader.

```javascript
const material = new THREE.ShaderMaterial({
  vertexShader: `
    varying vec2 vUv;
    varying vec3 vNormal;
    varying vec3 vPosition;

    void main() {
      vUv = uv;
      vNormal = normalize(normalMatrix * normal);
      vPosition = (modelViewMatrix * vec4(position, 1.0)).xyz;

      gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
    }
  `,
  fragmentShader: `
    varying vec2 vUv;
    varying vec3 vNormal;
    varying vec3 vPosition;

    void main() {
      // Use interpolated values
      gl_FragColor = vec4(vNormal * 0.5 + 0.5, 1.0);
    }
  `,
});
```

## Common Shader Patterns

### Texture Sampling

```javascript
const material = new THREE.ShaderMaterial({
  uniforms: {
    map: { value: texture },
  },
  vertexShader: `
    varying vec2 vUv;

    void main() {
      vUv = uv;
      gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
    }
  `,
  fragmentShader: `
    uniform sampler2D map;
    varying vec2 vUv;

    void main() {
      vec4 texColor = texture2D(map, vUv);
      gl_FragColor = texColor;
    }
  `,
});
```

### Vertex Displacement

```javascript
const material = new THREE.ShaderMaterial({
  uniforms: {
    time: { value: 0 },
    amplitude: { value: 0.5 },
  },
  vertexShader: `
    uniform float time;
    uniform float amplitude;

    void main() {
      vec3 pos = position;

      // Wave displacement
      pos.z += sin(pos.x * 5.0 + time) * amplitude;
      pos.z += sin(pos.y * 5.0 + time) * amplitude;

      gl_Position = projectionMatrix * modelViewMatrix * vec4(pos, 1.0);
    }
  `,
  fragmentShader: `
    void main() {
      gl_FragColor = vec4(0.5, 0.8, 1.0, 1.0);
    }
  `,
});
```

### Fresnel Effect

```javascript
const material = new THREE.ShaderMaterial({
  vertexShader: `
    varying vec3 vNormal;
    varying vec3 vWorldPosition;

    void main() {
      vNormal = normalize(normalMatrix * normal);
      vWorldPosition = (modelMatrix * vec4(position, 1.0)).xyz;
      gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
    }
  `,
  fragmentShader: `
    varying vec3 vNormal;
    varying vec3 vWorldPosition;

    void main() {
      // cameraPosition is auto-provided by ShaderMaterial
      vec3 viewDirection = normalize(cameraPosition - vWorldPosition);
      float fresnel = pow(1.0 - dot(viewDirection, vNormal), 3.0);

      vec3 baseColor = vec3(0.0, 0.0, 0.5);
      vec3 fresnelColor = vec3(0.5, 0.8, 1.0);

      gl_FragColor = vec4(mix(baseColor, fresnelColor, fresnel), 1.0);
    }
  `,
});
```

### Noise-Based Effects

```glsl
// Simple noise function
float random(vec2 st) {
  return fract(sin(dot(st.xy, vec2(12.9898, 78.233))) * 43758.5453);
}

// Value noise
float noise(vec2 st) {
  vec2 i = floor(st);
  vec2 f = fract(st);

  float a = random(i);
  float b = random(i + vec2(1.0, 0.0));
  float c = random(i + vec2(0.0, 1.0));
  float d = random(i + vec2(1.0, 1.0));

  vec2 u = f * f * (3.0 - 2.0 * f);

  return mix(a, b, u.x) + (c - a) * u.y * (1.0 - u.x) + (d - b) * u.x * u.y;
}

// Usage
float n = noise(vUv * 10.0 + time);
```

### Gradient

```glsl
// Linear gradient
vec3 color = mix(colorA, colorB, vUv.y);

// Radial gradient
float dist = distance(vUv, vec2(0.5));
vec3 color = mix(centerColor, edgeColor, dist * 2.0);

// Smooth gradient with custom curve
float t = smoothstep(0.0, 1.0, vUv.y);
vec3 color = mix(colorA, colorB, t);
```

### Rim Lighting

```javascript
const material = new THREE.ShaderMaterial({
  vertexShader: `
    varying vec3 vNormal;
    varying vec3 vViewPosition;

    void main() {
      vNormal = normalize(normalMatrix * normal);
      vec4 mvPosition = modelViewMatrix * vec4(position, 1.0);
      vViewPosition = mvPosition.xyz;
      gl_Position = projectionMatrix * mvPosition;
    }
  `,
  fragmentShader: `
    varying vec3 vNormal;
    varying vec3 vViewPosition;

    void main() {
      vec3 viewDir = normalize(-vViewPosition);
      float rim = 1.0 - max(0.0, dot(viewDir, vNormal));
      rim = pow(rim, 4.0);

      vec3 baseColor = vec3(0.2, 0.2, 0.8);
      vec3 rimColor = vec3(1.0, 0.5, 0.0);

      gl_FragColor = vec4(baseColor + rimColor * rim, 1.0);
    }
  `,
});
```

### Dissolve Effect

```glsl
uniform float progress;
uniform sampler2D noiseMap;

void main() {
  float noise = texture2D(noiseMap, vUv).r;

  if (noise < progress) {
    discard;
  }

  // Edge glow
  float edge = smoothstep(progress, progress + 0.1, noise);
  vec3 edgeColor = vec3(1.0, 0.5, 0.0);
  vec3 baseColor = vec3(0.5);

  gl_FragColor = vec4(mix(edgeColor, baseColor, edge), 1.0);
}
```

## Extending Built-in Materials

### onBeforeCompile

Modify existing material shaders.

```javascript
const material = new THREE.MeshStandardMaterial({ color: 0x00ff00 });

material.onBeforeCompile = (shader) => {
  // Add custom uniform
  shader.uniforms.time = { value: 0 };

  // Store reference for updates
  material.userData.shader = shader;

  // Modify vertex shader
  shader.vertexShader = shader.vertexShader.replace(
    "#include <begin_vertex>",
    `
    #include <begin_vertex>
    transformed.y += sin(position.x * 10.0 + time) * 0.1;
    `,
  );

  // Add uniform declaration
  shader.vertexShader = "uniform float time;\n" + shader.vertexShader;
};

// Update in animation loop
if (material.userData.shader) {
  material.userData.shader.uniforms.time.value = clock.getElapsedTime();
}
```

### Common Injection Points

```javascript
// Vertex shader chunks
"#include <begin_vertex>"; // After position is calculated
"#include <project_vertex>"; // After gl_Position
"#include <beginnormal_vertex>"; // Normal calculation start

// Fragment shader chunks
"#include <color_fragment>"; // After diffuse color
"#include <output_fragment>"; // Final output
"#include <fog_fragment>"; // After fog applied
```

## GLSL Built-in Functions

### Math Functions

```glsl
// Basic
abs(x), sign(x), floor(x), ceil(x), fract(x)
mod(x, y), min(x, y), max(x, y), clamp(x, min, max)
mix(a, b, t), step(edge, x), smoothstep(edge0, edge1, x)

// Trigonometry
sin(x), cos(x), tan(x)
asin(x), acos(x), atan(y, x), atan(x)
radians(degrees), degrees(radians)

// Exponential
pow(x, y), exp(x), log(x), exp2(x), log2(x)
sqrt(x), inversesqrt(x)
```

### Vector Functions

```glsl
// Length and distance
length(v), distance(p0, p1), dot(x, y), cross(x, y)

// Normalization
normalize(v)

// Reflection and refraction
reflect(I, N), refract(I, N, eta)

// Component-wise
lessThan(x, y), lessThanEqual(x, y)
greaterThan(x, y), greaterThanEqual(x, y)
equal(x, y), notEqual(x, y)
any(bvec), all(bvec)
```

### Texture Functions

```glsl
// GLSL 1.0 (default) - use texture2D/textureCube
texture2D(sampler, coord)
texture2D(sampler, coord, bias)
textureCube(sampler, coord)

// GLSL 3.0 (glslVersion: THREE.GLSL3) - use texture()
// texture(sampler, coord) replaces texture2D/textureCube
// Also use: out vec4 fragColor instead of gl_FragColor

// Texture size (GLSL 1.30+)
textureSize(sampler, lod)
```

## Common Material Properties

```javascript
const material = new THREE.ShaderMaterial({
  uniforms: {
    /* ... */
  },
  vertexShader: "/* ... */",
  fragmentShader: "/* ... */",

  // Rendering
  transparent: true,
  opacity: 1.0,
  side: THREE.DoubleSide,
  depthTest: true,
  depthWrite: true,

  // Blending
  blending: THREE.NormalBlending,
  // AdditiveBlending, SubtractiveBlending, MultiplyBlending

  // Wireframe
  wireframe: false,
  wireframeLinewidth: 1, // Note: >1 has no effect on most platforms (WebGL limitation)

  // Extensions
  extensions: {
    derivatives: true, // For fwidth, dFdx, dFdy
    fragDepth: true, // gl_FragDepth
    drawBuffers: true, // Multiple render targets
    shaderTextureLOD: true, // texture2DLod
  },

  // GLSL version
  glslVersion: THREE.GLSL3, // For WebGL2 features
});
```

## Shader Includes

### Using Three.js Shader Chunks

```javascript
import { ShaderChunk } from "three";

const fragmentShader = `
  ${ShaderChunk.common}
  ${ShaderChunk.packing}

  uniform sampler2D depthTexture;
  varying vec2 vUv;

  void main() {
    float depth = texture2D(depthTexture, vUv).r;
    float linearDepth = perspectiveDepthToViewZ(depth, 0.1, 1000.0);
    gl_FragColor = vec4(vec3(-linearDepth / 100.0), 1.0);
  }
`;
```

### External Shader Files

```javascript
// With vite/webpack
import vertexShader from "./shaders/vertex.glsl";
import fragmentShader from "./shaders/fragment.glsl";

const material = new THREE.ShaderMaterial({
  vertexShader,
  fragmentShader,
});
```

## Instanced Shaders

```javascript
// Instanced attribute
const offsets = new Float32Array(instanceCount * 3);
// Fill offsets...
geometry.setAttribute("offset", new THREE.InstancedBufferAttribute(offsets, 3));

const material = new THREE.ShaderMaterial({
  vertexShader: `
    attribute vec3 offset;

    void main() {
      vec3 pos = position + offset;
      gl_Position = projectionMatrix * modelViewMatrix * vec4(pos, 1.0);
    }
  `,
  fragmentShader: `
    void main() {
      gl_FragColor = vec4(1.0, 0.0, 0.0, 1.0);
    }
  `,
});
```

## Debugging Shaders

```javascript
// Check for compile errors
material.onBeforeCompile = (shader) => {
  console.log("Vertex Shader:", shader.vertexShader);
  console.log("Fragment Shader:", shader.fragmentShader);
};

// Visual debugging
fragmentShader: `
  void main() {
    // Debug UV
    gl_FragColor = vec4(vUv, 0.0, 1.0);

    // Debug normals
    gl_FragColor = vec4(vNormal * 0.5 + 0.5, 1.0);

    // Debug position
    gl_FragColor = vec4(vPosition * 0.1 + 0.5, 1.0);
  }
`;

// Check WebGL errors
renderer.debug.checkShaderErrors = true;
```

## Performance Tips

1. **Minimize uniforms**: Group related values into vectors
2. **Avoid conditionals**: Use mix/step instead of if/else
3. **Precalculate**: Move calculations to JS when possible
4. **Use textures**: For complex functions, use lookup tables
5. **Limit overdraw**: Avoid transparent objects when possible

```glsl
// Instead of:
if (value > 0.5) {
  color = colorA;
} else {
  color = colorB;
}

// Use:
color = mix(colorB, colorA, step(0.5, value));
```

## See Also

- `threejs-material-systems` - Built-in material types
- `threejs-postprocessing` - Full-screen shader effects
- `threejs-texture-management` - Texture sampling in shaders


## Skill: `threejs-shadows`
*Source: GameStudio-main*

# Three.js Shadows

## When to Use

Use this skill when:
- Implementing realistic shadows
- Optimizing shadow performance
- Setting up shadow casting/receiving
- Fixing shadow artifacts
- Implementing dynamic shadows
- Mobile shadow optimization

## Core Principles

1. **Selective Shadows**: Not everything needs to cast shadows
2. **Appropriate Shadow Maps**: Size based on importance
3. **CSM for Terrain**: Cascaded Shadow Maps for large areas
4. **Soft Shadows**: Use PCF or PCFSS for realism
5. **Mobile Optimization**: Reduce quality on low-end devices
6. **Static Baking**: Bake shadows when possible

## Implementation

### 1. Shadow Manager

```typescript
// shadows/ShadowManager.ts
import * as THREE from 'three';

export interface ShadowConfig {
  enabled?: boolean;
  type?: THREE.ShadowMapType;
  autoUpdate?: boolean;
  needsUpdate?: boolean;
}

export interface LightShadowConfig {
  mapSize?: number;
  camera?: {
    near?: number;
    far?: number;
    left?: number;
    right?: number;
    top?: number;
    bottom?: number;
    fov?: number;
  };
  bias?: number;
  normalBias?: number;
  radius?: number;
}

export class ShadowManager {
  private renderer: THREE.WebGLRenderer;
  private scene: THREE.Scene;

  constructor(renderer: THREE.WebGLRenderer, scene: THREE.Scene) {
    this.renderer = renderer;
    this.scene = scene;
  }

  enable(config: ShadowConfig = {}): void {
    this.renderer.shadowMap.enabled = config.enabled ?? true;
    this.renderer.shadowMap.type = config.type ?? THREE.PCFSoftShadowMap;
    this.renderer.shadowMap.autoUpdate = config.autoUpdate ?? true;
    this.renderer.shadowMap.needsUpdate = config.needsUpdate ?? true;
  }

  disable(): void {
    this.renderer.shadowMap.enabled = false;
  }

  configureLightShadow(light: THREE.Light, config: LightShadowConfig = {}): void {
    if (!light.shadow) return;

    // Shadow map size
    const mapSize = config.mapSize ?? 2048;
    light.shadow.mapSize.width = mapSize;
    light.shadow.mapSize.height = mapSize;

    // Shadow camera
    if (light.shadow.camera) {
      const camera = light.shadow.camera;

      if (config.camera) {
        if ('near' in config.camera) camera.near = config.camera.near!;
        if ('far' in config.camera) camera.far = config.camera.far!;

        if (camera instanceof THREE.OrthographicCamera) {
          if ('left' in config.camera) camera.left = config.camera.left!;
          if ('right' in config.camera) camera.right = config.camera.right!;
          if ('top' in config.camera) camera.top = config.camera.top!;
          if ('bottom' in config.camera) camera.bottom = config.camera.bottom!;
        } else if (camera instanceof THREE.PerspectiveCamera) {
          if ('fov' in config.camera) camera.fov = config.camera.fov!;
        }

        camera.updateProjectionMatrix();
      }
    }

    // Bias
    if (config.bias !== undefined) {
      light.shadow.bias = config.bias;
    }

    if (config.normalBias !== undefined) {
      light.shadow.normalBias = config.normalBias;
    }

    if (config.radius !== undefined) {
      light.shadow.radius = config.radius;
    }

    light.shadow.needsUpdate = true;
  }

  configureDirectionalLight(
    light: THREE.DirectionalLight,
    config: LightShadowConfig = {}
  ): void {
    light.castShadow = true;

    this.configureLightShadow(light, {
      mapSize: config.mapSize ?? 2048,
      camera: {
        near: config.camera?.near ?? 0.5,
        far: config.camera?.far ?? 500,
        left: config.camera?.left ?? -50,
        right: config.camera?.right ?? 50,
        top: config.camera?.top ?? 50,
        bottom: config.camera?.bottom ?? -50,
      },
      bias: config.bias ?? -0.0001,
      normalBias: config.normalBias ?? 0.02,
      ...config,
    });
  }

  configureSpotLight(light: THREE.SpotLight, config: LightShadowConfig = {}): void {
    light.castShadow = true;

    this.configureLightShadow(light, {
      mapSize: config.mapSize ?? 1024,
      camera: {
        near: config.camera?.near ?? 0.5,
        far: config.camera?.far ?? 500,
        fov: config.camera?.fov ?? 50,
      },
      bias: config.bias ?? -0.0001,
      normalBias: config.normalBias ?? 0.02,
      ...config,
    });
  }

  configurePointLight(light: THREE.PointLight, config: LightShadowConfig = {}): void {
    light.castShadow = true;

    this.configureLightShadow(light, {
      mapSize: config.mapSize ?? 512,
      camera: {
        near: config.camera?.near ?? 0.5,
        far: config.camera?.far ?? 500,
      },
      bias: config.bias ?? -0.0001,
      normalBias: config.normalBias ?? 0.02,
      ...config,
    });
  }

  enableCastShadow(object: THREE.Object3D, recursive = true): void {
    object.castShadow = true;

    if (recursive) {
      object.traverse((child) => {
        if (child instanceof THREE.Mesh) {
          child.castShadow = true;
        }
      });
    }
  }

  enableReceiveShadow(object: THREE.Object3D, recursive = true): void {
    object.receiveShadow = true;

    if (recursive) {
      object.traverse((child) => {
        if (child instanceof THREE.Mesh) {
          child.receiveShadow = true;
        }
      });
    }
  }

  visualizeShadowCamera(light: THREE.Light): THREE.CameraHelper | null {
    if (!light.shadow || !light.shadow.camera) return null;

    const helper = new THREE.CameraHelper(light.shadow.camera);
    this.scene.add(helper);

    return helper;
  }

  optimizeForMobile(): void {
    // Reduce shadow map sizes
    this.scene.traverse((object) => {
      if (object instanceof THREE.Light && object.shadow) {
        object.shadow.mapSize.width = 512;
        object.shadow.mapSize.height = 512;
      }
    });

    // Use basic shadow map for better performance
    this.renderer.shadowMap.type = THREE.BasicShadowMap;
  }
}
```

### 2. Cascaded Shadow Maps (CSM)

```typescript
// shadows/CSMShadowManager.ts
import * as THREE from 'three';
import { CSM } from 'three/examples/jsm/csm/CSM';
import { CSMParameters } from 'three/examples/jsm/csm/CSMShader';

export class CSMShadowManager {
  private csm: CSM;
  private scene: THREE.Scene;
  private camera: THREE.Camera;

  constructor(
    scene: THREE.Scene,
    camera: THREE.Camera,
    renderer: THREE.WebGLRenderer,
    config: Partial<CSMParameters> = {}
  ) {
    this.scene = scene;
    this.camera = camera;

    this.csm = new CSM({
      maxFar: config.maxFar ?? 200,
      cascades: config.cascades ?? 4,
      mode: config.mode ?? 'practical',
      parent: scene,
      shadowMapSize: config.shadowMapSize ?? 2048,
      lightDirection: config.lightDirection ?? new THREE.Vector3(1, -1, 1).normalize(),
      camera: camera,
      ...config,
    });
  }

  update(): void {
    this.csm.update();
  }

  setLightDirection(direction: THREE.Vector3): void {
    this.csm.lightDirection.copy(direction);
  }

  setupMaterial(material: THREE.Material): void {
    this.csm.setupMaterial(material);
  }

  dispose(): void {
    this.csm.dispose();
  }

  get shadowMap(): THREE.DepthTexture[] {
    return this.csm.shadowMaps;
  }
}
```

### 3. Contact Shadows

```typescript
// shadows/ContactShadows.ts
import * as THREE from 'three';

export interface ContactShadowsConfig {
  opacity?: number;
  width?: number;
  height?: number;
  blur?: number;
  far?: number;
  resolution?: number;
}

export class ContactShadows {
  private scene: THREE.Scene;
  private camera: THREE.OrthographicCamera;
  private renderTarget: THREE.WebGLRenderTarget;
  private depthMaterial: THREE.MeshDepthMaterial;
  private blurPlane: THREE.Mesh;
  private shadowGroup: THREE.Group;

  constructor(scene: THREE.Scene, config: ContactShadowsConfig = {}) {
    this.scene = scene;

    const width = config.width ?? 10;
    const height = config.height ?? 10;
    const resolution = config.resolution ?? 512;

    // Shadow camera
    this.camera = new THREE.OrthographicCamera(
      -width / 2,
      width / 2,
      height / 2,
      -height / 2,
      0,
      config.far ?? 10
    );

    // Render target
    this.renderTarget = new THREE.WebGLRenderTarget(resolution, resolution);

    // Depth material
    this.depthMaterial = new THREE.MeshDepthMaterial();
    this.depthMaterial.depthPacking = THREE.RGBADepthPacking;
    this.depthMaterial.blending = THREE.NoBlending;

    // Shadow plane
    const shadowGeometry = new THREE.PlaneGeometry(width, height);
    const shadowMaterial = new THREE.MeshBasicMaterial({
      map: this.renderTarget.texture,
      opacity: config.opacity ?? 0.5,
      transparent: true,
      depthWrite: false,
    });

    this.blurPlane = new THREE.Mesh(shadowGeometry, shadowMaterial);
    this.blurPlane.rotation.x = -Math.PI / 2;

    this.shadowGroup = new THREE.Group();
    this.shadowGroup.add(this.blurPlane);
    this.scene.add(this.shadowGroup);
  }

  update(renderer: THREE.WebGLRenderer, objectsToCast: THREE.Object3D[]): void {
    // Store original materials
    const originalMaterials = new Map<THREE.Mesh, THREE.Material | THREE.Material[]>();

    objectsToCast.forEach((obj) => {
      obj.traverse((child) => {
        if (child instanceof THREE.Mesh) {
          originalMaterials.set(child, child.material);
          child.material = this.depthMaterial;
        }
      });
    });

    // Render depth
    const originalRenderTarget = renderer.getRenderTarget();
    renderer.setRenderTarget(this.renderTarget);
    renderer.render(this.scene, this.camera);
    renderer.setRenderTarget(originalRenderTarget);

    // Restore materials
    originalMaterials.forEach((material, mesh) => {
      mesh.material = material;
    });
  }

  setPosition(position: THREE.Vector3): void {
    this.shadowGroup.position.copy(position);
    this.camera.position.copy(position);
    this.camera.position.y += 5;
    this.camera.lookAt(position);
  }

  dispose(): void {
    this.renderTarget.dispose();
    this.depthMaterial.dispose();
    this.blurPlane.geometry.dispose();
    (this.blurPlane.material as THREE.Material).dispose();
    this.scene.remove(this.shadowGroup);
  }
}
```

### 4. Adaptive Shadow Quality

```typescript
// shadows/AdaptiveShadowQuality.ts
import * as THREE from 'three';

export type ShadowQuality = 'low' | 'medium' | 'high' | 'ultra';

export class AdaptiveShadowQuality {
  private renderer: THREE.WebGLRenderer;
  private lights: THREE.Light[] = [];

  private qualitySettings = {
    low: {
      shadowMapType: THREE.BasicShadowMap,
      mapSize: 512,
      enabled: true,
      bias: -0.001,
    },
    medium: {
      shadowMapType: THREE.PCFShadowMap,
      mapSize: 1024,
      enabled: true,
      bias: -0.0005,
    },
    high: {
      shadowMapType: THREE.PCFSoftShadowMap,
      mapSize: 2048,
      enabled: true,
      bias: -0.0001,
    },
    ultra: {
      shadowMapType: THREE.VSMShadowMap,
      mapSize: 4096,
      enabled: true,
      bias: -0.00005,
    },
  };

  constructor(renderer: THREE.WebGLRenderer) {
    this.renderer = renderer;
  }

  registerLight(light: THREE.Light): void {
    this.lights.push(light);
  }

  setQuality(quality: ShadowQuality): void {
    const settings = this.qualitySettings[quality];

    this.renderer.shadowMap.enabled = settings.enabled;
    this.renderer.shadowMap.type = settings.shadowMapType;

    this.lights.forEach((light) => {
      if (light.shadow) {
        light.shadow.mapSize.width = settings.mapSize;
        light.shadow.mapSize.height = settings.mapSize;
        light.shadow.bias = settings.bias;
        light.shadow.needsUpdate = true;
      }
    });
  }

  autoDetectQuality(): ShadowQuality {
    // Detect based on device capabilities
    const isMobile = /iPhone|iPad|iPod|Android/i.test(navigator.userAgent);
    const gpuTier = this.detectGPUTier();

    if (isMobile) {
      return gpuTier === 'high' ? 'medium' : 'low';
    }

    switch (gpuTier) {
      case 'low':
        return 'medium';
      case 'medium':
        return 'high';
      case 'high':
        return 'ultra';
      default:
        return 'medium';
    }
  }

  private detectGPUTier(): 'low' | 'medium' | 'high' {
    const canvas = document.createElement('canvas');
    const gl = canvas.getContext('webgl') || canvas.getContext('experimental-webgl');

    if (!gl) return 'low';

    const debugInfo = (gl as WebGLRenderingContext).getExtension('WEBGL_debug_renderer_info');
    if (!debugInfo) return 'medium';

    const renderer = (gl as WebGLRenderingContext).getParameter(
      debugInfo.UNMASKED_RENDERER_WEBGL
    );

    if (/Mali-4|Adreno \(TM\) 3|PowerVR SGX/i.test(renderer)) {
      return 'low';
    } else if (/Apple A1[2-9]|Adreno \(TM\) [67]|Mali-G7|RTX|GTX/i.test(renderer)) {
      return 'high';
    }

    return 'medium';
  }
}
```

## Usage Examples

```typescript
// Example 1: Basic shadow setup
import { ShadowManager } from './shadows/ShadowManager';

const shadowManager = new ShadowManager(renderer, scene);

// Enable shadows
shadowManager.enable({
  type: THREE.PCFSoftShadowMap,
  autoUpdate: true,
});

// Configure directional light
const sunLight = new THREE.DirectionalLight(0xffffff, 1);
shadowManager.configureDirectionalLight(sunLight, {
  mapSize: 2048,
  camera: {
    left: -50,
    right: 50,
    top: 50,
    bottom: -50,
    near: 0.5,
    far: 500,
  },
  bias: -0.0001,
});

// Enable shadows on objects
const player = scene.getObjectByName('player');
shadowManager.enableCastShadow(player, true);

const ground = scene.getObjectByName('ground');
shadowManager.enableReceiveShadow(ground, false);

// Example 2: CSM for large terrain
import { CSMShadowManager } from './shadows/CSMShadowManager';

const csmManager = new CSMShadowManager(scene, camera, renderer, {
  cascades: 4,
  maxFar: 200,
  shadowMapSize: 2048,
  lightDirection: new THREE.Vector3(1, -1, 1).normalize(),
});

// Setup materials
terrain.traverse((child) => {
  if (child instanceof THREE.Mesh) {
    csmManager.setupMaterial(child.material);
  }
});

function animate() {
  csmManager.update();
  renderer.render(scene, camera);
}

// Example 3: Adaptive quality
import { AdaptiveShadowQuality } from './shadows/AdaptiveShadowQuality';

const adaptiveQuality = new AdaptiveShadowQuality(renderer);
adaptiveQuality.registerLight(sunLight);
adaptiveQuality.registerLight(spotLight);

// Auto-detect and apply
const quality = adaptiveQuality.autoDetectQuality();
adaptiveQuality.setQuality(quality);

// Or manual control
adaptiveQuality.setQuality('medium');

// Example 4: Contact shadows
import { ContactShadows } from './shadows/ContactShadows';

const contactShadows = new ContactShadows(scene, {
  opacity: 0.5,
  width: 20,
  height: 20,
  blur: 1,
  far: 10,
  resolution: 512,
});

function animate() {
  contactShadows.update(renderer, [player, enemy1, enemy2]);
  renderer.render(scene, camera);
}
```

## Checklist

- [ ] Enable shadow maps on renderer
- [ ] Configure shadow casting lights
- [ ] Set appropriate shadow map sizes (512-2048)
- [ ] Enable castShadow on dynamic objects
- [ ] Enable receiveShadow on ground/walls
- [ ] Adjust shadow camera frustum to fit scene
- [ ] Set shadow bias to prevent artifacts
- [ ] Test shadow quality on target devices
- [ ] Use CSM for large outdoor scenes
- [ ] Implement adaptive quality for mobile
- [ ] Profile shadow performance
- [ ] Optimize shadow map sizes based on distance

## Common Pitfalls

1. **Shadow acne**: Increase bias or normalBias
2. **Peter panning**: Decrease bias
3. **Low resolution shadows**: Increase mapSize
4. **Shadows cut off**: Adjust shadow camera frustum
5. **Too many shadow maps**: Use fewer lights with shadows
6. **Not updating shadow maps**: Set needsUpdate = true
7. **High map sizes on mobile**: Causes memory/performance issues

## Performance Tips

### Map Sizes
- Distant lights: 512x512
- Medium importance: 1024x1024
- Main light: 2048x2048
- Never exceed 4096x4096

### Shadow Types (performance order)
1. BasicShadowMap (fastest, lowest quality)
2. PCFShadowMap (good balance)
3. PCFSoftShadowMap (better quality, slower)
4. VSMShadowMap (best quality, slowest)

### Optimization Strategies
- Limit shadow-casting lights to 1-3
- Use directional lights (1 shadow map) over point lights (6 shadow maps)
- Disable shadows on small/distant objects
- Use contact shadows for subtle ground shadows
- Bake static shadows into lightmaps
- Use CSM only for large terrains
- Update shadow maps selectively (not every frame)
- Reduce shadow camera far plane
- Use lower resolution for point/spot lights

### Mobile Specific
- Use BasicShadowMap or PCFShadowMap
- Max 512-1024 shadow map size
- Limit to 1-2 shadow-casting lights
- Consider disabling shadows entirely on low-end devices

## Related Skills

- `threejs-lighting` - Light setup
- `threejs-scene-setup` - Renderer configuration
- `mobile-performance` - Mobile optimization
- `threejs-material-systems` - Material shadow response


## Skill: `threejs-sprites`
*Source: GameStudio-main*

# Three.js Sprites

## When to Use

Use this skill when:
- Creating 2D elements in 3D space (labels, icons, UI)
- Implementing billboards (always face camera)
- Building sprite-based particle systems
- Creating foliage, grass, trees (impostors)
- Implementing health bars, damage numbers
- Making retro-style sprite graphics

## Core Principles

1. **Always Face Camera**: Sprites are always front-facing
2. **Depth Testing**: Sprites respect 3D depth
3. **Texture Atlases**: Batch sprites efficiently
4. **Performance**: Cheaper than 3D meshes
5. **Resolution Independence**: Scale without quality loss
6. **Alpha Blending**: Support transparency

## Implementation

### 1. Sprite Manager

```typescript
// sprites/SpriteManager.ts
import * as THREE from 'three';

export interface SpriteConfig {
  texture?: THREE.Texture;
  color?: THREE.ColorRepresentation;
  opacity?: number;
  size?: number;
  sizeAttenuation?: boolean;
  depthTest?: boolean;
  depthWrite?: boolean;
  blending?: THREE.Blending;
}

export class SpriteManager {
  private scene: THREE.Scene;
  private sprites = new Map<string, THREE.Sprite>();

  constructor(scene: THREE.Scene) {
    this.scene = scene;
  }

  createSprite(id: string, config: SpriteConfig = {}): THREE.Sprite {
    const material = new THREE.SpriteMaterial({
      map: config.texture,
      color: config.color ?? 0xffffff,
      opacity: config.opacity ?? 1,
      sizeAttenuation: config.sizeAttenuation ?? true,
      depthTest: config.depthTest ?? true,
      depthWrite: config.depthWrite ?? false,
      transparent: true,
      blending: config.blending ?? THREE.NormalBlending,
    });

    const sprite = new THREE.Sprite(material);

    if (config.size) {
      sprite.scale.set(config.size, config.size, 1);
    }

    this.sprites.set(id, sprite);
    this.scene.add(sprite);

    return sprite;
  }

  getSprite(id: string): THREE.Sprite | undefined {
    return this.sprites.get(id);
  }

  updateSpriteTexture(id: string, texture: THREE.Texture): void {
    const sprite = this.sprites.get(id);
    if (sprite && sprite.material instanceof THREE.SpriteMaterial) {
      sprite.material.map = texture;
      sprite.material.needsUpdate = true;
    }
  }

  updateSpriteColor(id: string, color: THREE.ColorRepresentation): void {
    const sprite = this.sprites.get(id);
    if (sprite && sprite.material instanceof THREE.SpriteMaterial) {
      sprite.material.color.set(color);
    }
  }

  updateSpriteOpacity(id: string, opacity: number): void {
    const sprite = this.sprites.get(id);
    if (sprite && sprite.material instanceof THREE.SpriteMaterial) {
      sprite.material.opacity = opacity;
    }
  }

  removeSprite(id: string): void {
    const sprite = this.sprites.get(id);
    if (sprite) {
      this.scene.remove(sprite);
      sprite.material.dispose();
      this.sprites.delete(id);
    }
  }

  dispose(): void {
    this.sprites.forEach((sprite) => {
      this.scene.remove(sprite);
      sprite.material.dispose();
    });
    this.sprites.clear();
  }
}
```

### 2. Sprite Animation System

```typescript
// sprites/SpriteAnimation.ts
import * as THREE from 'three';

export interface SpriteFrame {
  u: number; // UV coordinates
  v: number;
  width: number;
  height: number;
}

export class SpriteAnimation {
  private sprite: THREE.Sprite;
  private frames: SpriteFrame[];
  private currentFrame = 0;
  private frameTime: number;
  private elapsedTime = 0;
  private loop: boolean;
  private playing = false;

  constructor(
    sprite: THREE.Sprite,
    frames: SpriteFrame[],
    fps: number = 12,
    loop: boolean = true
  ) {
    this.sprite = sprite;
    this.frames = frames;
    this.frameTime = 1 / fps;
    this.loop = loop;
  }

  play(): void {
    this.playing = true;
    this.currentFrame = 0;
    this.elapsedTime = 0;
  }

  stop(): void {
    this.playing = false;
  }

  pause(): void {
    this.playing = false;
  }

  resume(): void {
    this.playing = true;
  }

  update(deltaTime: number): void {
    if (!this.playing) return;

    this.elapsedTime += deltaTime;

    if (this.elapsedTime >= this.frameTime) {
      this.elapsedTime = 0;
      this.currentFrame++;

      if (this.currentFrame >= this.frames.length) {
        if (this.loop) {
          this.currentFrame = 0;
        } else {
          this.currentFrame = this.frames.length - 1;
          this.playing = false;
        }
      }

      this.applyFrame();
    }
  }

  private applyFrame(): void {
    const frame = this.frames[this.currentFrame];
    const material = this.sprite.material as THREE.SpriteMaterial;

    if (material.map) {
      material.map.offset.set(frame.u, frame.v);
      material.map.repeat.set(frame.width, frame.height);
    }
  }

  getCurrentFrame(): number {
    return this.currentFrame;
  }

  isPlaying(): boolean {
    return this.playing;
  }
}
```

### 3. Texture Atlas for Sprites

```typescript
// sprites/SpriteAtlas.ts
import * as THREE from 'three';
import { SpriteFrame } from './SpriteAnimation';

export interface AtlasConfig {
  texture: THREE.Texture;
  frameWidth: number;
  frameHeight: number;
  columns: number;
  rows: number;
}

export class SpriteAtlas {
  private texture: THREE.Texture;
  private frameWidth: number;
  private frameHeight: number;
  private columns: number;
  private rows: number;

  constructor(config: AtlasConfig) {
    this.texture = config.texture;
    this.frameWidth = config.frameWidth;
    this.frameHeight = config.frameHeight;
    this.columns = config.columns;
    this.rows = config.rows;

    // Configure texture
    this.texture.wrapS = THREE.ClampToEdgeWrapping;
    this.texture.wrapT = THREE.ClampToEdgeWrapping;
    this.texture.minFilter = THREE.LinearFilter;
    this.texture.magFilter = THREE.NearestFilter; // Pixel-perfect
  }

  getFrame(index: number): SpriteFrame {
    const row = Math.floor(index / this.columns);
    const col = index % this.columns;

    const width = 1 / this.columns;
    const height = 1 / this.rows;

    return {
      u: col * width,
      v: 1 - (row + 1) * height, // Flip Y
      width,
      height,
    };
  }

  getFrameRange(start: number, end: number): SpriteFrame[] {
    const frames: SpriteFrame[] = [];

    for (let i = start; i <= end; i++) {
      frames.push(this.getFrame(i));
    }

    return frames;
  }

  getTexture(): THREE.Texture {
    return this.texture;
  }

  getTotalFrames(): number {
    return this.columns * this.rows;
  }
}
```

### 4. Billboard System (Always Face Camera)

```typescript
// sprites/BillboardSystem.ts
import * as THREE from 'three';

export type BillboardMode = 'spherical' | 'cylindrical' | 'none';

export class BillboardSystem {
  private objects = new Map<THREE.Object3D, BillboardMode>();
  private camera: THREE.Camera;

  constructor(camera: THREE.Camera) {
    this.camera = camera;
  }

  add(object: THREE.Object3D, mode: BillboardMode = 'spherical'): void {
    this.objects.set(object, mode);
  }

  remove(object: THREE.Object3D): void {
    this.objects.delete(object);
  }

  update(): void {
    const cameraPosition = this.camera.position;

    this.objects.forEach((mode, object) => {
      if (mode === 'spherical') {
        // Face camera completely
        object.lookAt(cameraPosition);
      } else if (mode === 'cylindrical') {
        // Face camera only on Y axis
        const targetPosition = new THREE.Vector3(
          cameraPosition.x,
          object.position.y,
          cameraPosition.z
        );
        object.lookAt(targetPosition);
      }
      // 'none' = no billboard effect
    });
  }

  clear(): void {
    this.objects.clear();
  }
}
```

### 5. Damage Number System

```typescript
// sprites/DamageNumberSystem.ts
import * as THREE from 'three';

export interface DamageNumberConfig {
  value: number;
  position: THREE.Vector3;
  color?: THREE.Color;
  duration?: number;
  scale?: number;
}

export class DamageNumberSystem {
  private scene: THREE.Scene;
  private canvas: HTMLCanvasElement;
  private context: CanvasRenderingContext2D;
  private activeNumbers: Array<{
    sprite: THREE.Sprite;
    startY: number;
    lifetime: number;
    maxLifetime: number;
  }> = [];

  constructor(scene: THREE.Scene) {
    this.scene = scene;

    // Create canvas for text rendering
    this.canvas = document.createElement('canvas');
    this.canvas.width = 128;
    this.canvas.height = 64;
    this.context = this.canvas.getContext('2d')!;
  }

  spawn(config: DamageNumberConfig): void {
    const texture = this.createTextTexture(
      config.value.toString(),
      config.color ?? new THREE.Color(0xffffff)
    );

    const material = new THREE.SpriteMaterial({
      map: texture,
      transparent: true,
      depthTest: false,
    });

    const sprite = new THREE.Sprite(material);
    sprite.position.copy(config.position);

    const scale = config.scale ?? 1;
    sprite.scale.set(scale, scale * 0.5, 1);

    this.scene.add(sprite);

    this.activeNumbers.push({
      sprite,
      startY: config.position.y,
      lifetime: 0,
      maxLifetime: config.duration ?? 1,
    });
  }

  private createTextTexture(text: string, color: THREE.Color): THREE.Texture {
    const ctx = this.context;

    // Clear canvas
    ctx.clearRect(0, 0, this.canvas.width, this.canvas.height);

    // Draw text
    ctx.font = 'bold 48px Arial';
    ctx.fillStyle = `rgb(${color.r * 255}, ${color.g * 255}, ${color.b * 255})`;
    ctx.textAlign = 'center';
    ctx.textBaseline = 'middle';
    ctx.fillText(text, this.canvas.width / 2, this.canvas.height / 2);

    // Add outline
    ctx.strokeStyle = 'black';
    ctx.lineWidth = 4;
    ctx.strokeText(text, this.canvas.width / 2, this.canvas.height / 2);

    const texture = new THREE.CanvasTexture(this.canvas);
    texture.needsUpdate = true;

    return texture;
  }

  update(deltaTime: number): void {
    for (let i = this.activeNumbers.length - 1; i >= 0; i--) {
      const number = this.activeNumbers[i];
      number.lifetime += deltaTime;

      const t = number.lifetime / number.maxLifetime;

      // Float up
      number.sprite.position.y = number.startY + t * 2;

      // Fade out
      const material = number.sprite.material as THREE.SpriteMaterial;
      material.opacity = 1 - t;

      // Scale up then down
      const scale = 1 + Math.sin(t * Math.PI) * 0.3;
      number.sprite.scale.multiplyScalar(scale / number.sprite.scale.x);

      // Remove when done
      if (number.lifetime >= number.maxLifetime) {
        this.scene.remove(number.sprite);
        material.map?.dispose();
        material.dispose();
        this.activeNumbers.splice(i, 1);
      }
    }
  }

  clear(): void {
    this.activeNumbers.forEach(({ sprite }) => {
      this.scene.remove(sprite);
      sprite.material.dispose();
      if (sprite.material instanceof THREE.SpriteMaterial && sprite.material.map) {
        sprite.material.map.dispose();
      }
    });

    this.activeNumbers = [];
  }
}
```

## Usage Examples

```typescript
// Example 1: Basic sprite
import { SpriteManager } from './sprites/SpriteManager';

const spriteManager = new SpriteManager(scene);

const textureLoader = new THREE.TextureLoader();
const texture = await textureLoader.loadAsync('/textures/icon.png');

const iconSprite = spriteManager.createSprite('icon', {
  texture,
  size: 1,
  sizeAttenuation: true,
});

iconSprite.position.set(0, 2, 0);

// Example 2: Animated sprite
import { SpriteAnimation } from './sprites/SpriteAnimation';
import { SpriteAtlas } from './sprites/SpriteAtlas';

const atlasTexture = await textureLoader.loadAsync('/textures/character.png');

const atlas = new SpriteAtlas({
  texture: atlasTexture,
  frameWidth: 64,
  frameHeight: 64,
  columns: 8,
  rows: 4,
});

const sprite = spriteManager.createSprite('character', {
  texture: atlas.getTexture(),
  size: 2,
});

// Walk animation (frames 0-7)
const walkFrames = atlas.getFrameRange(0, 7);
const walkAnim = new SpriteAnimation(sprite, walkFrames, 12, true);
walkAnim.play();

function animate() {
  walkAnim.update(deltaTime);
}

// Example 3: Billboard system
import { BillboardSystem } from './sprites/BillboardSystem';

const billboard = spriteManager.createSprite('billboard', {
  texture: treeTexture,
  size: 3,
});

billboard.position.set(10, 0, 10);

const billboardSystem = new BillboardSystem(camera);
billboardSystem.add(billboard, 'cylindrical'); // Face camera on Y axis only

function animate() {
  billboardSystem.update();
}

// Example 4: Damage numbers
import { DamageNumberSystem } from './sprites/DamageNumberSystem';

const damageNumbers = new DamageNumberSystem(scene);

// When enemy takes damage
damageNumbers.spawn({
  value: 42,
  position: enemy.position.clone().add(new THREE.Vector3(0, 2, 0)),
  color: new THREE.Color(0xff0000),
  duration: 1.5,
  scale: 1.5,
});

function animate() {
  damageNumbers.update(deltaTime);
}

// Example 5: Health bar sprite
const healthBarCanvas = document.createElement('canvas');
healthBarCanvas.width = 128;
healthBarCanvas.height = 16;
const ctx = healthBarCanvas.getContext('2d')!;

function updateHealthBar(health: number, maxHealth: number): THREE.Texture {
  ctx.clearRect(0, 0, healthBarCanvas.width, healthBarCanvas.height);

  // Background
  ctx.fillStyle = 'black';
  ctx.fillRect(0, 0, healthBarCanvas.width, healthBarCanvas.height);

  // Health
  const healthWidth = (health / maxHealth) * (healthBarCanvas.width - 4);
  ctx.fillStyle = health > 0.5 * maxHealth ? 'green' : 'red';
  ctx.fillRect(2, 2, healthWidth, healthBarCanvas.height - 4);

  const texture = new THREE.CanvasTexture(healthBarCanvas);
  texture.needsUpdate = true;
  return texture;
}

const healthBarSprite = spriteManager.createSprite('healthBar', {
  texture: updateHealthBar(100, 100),
  size: 1,
});

healthBarSprite.position.set(0, 3, 0);
```

## Checklist

- [ ] Load sprite textures
- [ ] Create sprite materials
- [ ] Set appropriate blending mode
- [ ] Configure size attenuation
- [ ] Use texture atlases for multiple sprites
- [ ] Implement sprite animation if needed
- [ ] Add billboard behavior for trees/grass
- [ ] Test transparency and depth sorting
- [ ] Optimize sprite count
- [ ] Handle sprite disposal

## Common Pitfalls

1. **No depth testing**: Sprites always on top
2. **Wrong blending mode**: Artifacts around edges
3. **Depth write enabled**: Sorting issues
4. **High resolution textures**: Wasted memory
5. **Individual textures**: Use atlases
6. **Not disposing**: Memory leaks
7. **sizeAttenuation false**: Sprites don't scale with distance

## Performance Tips

### Sprite Optimization
- Use texture atlases (1 texture for many sprites)
- Keep sprite count reasonable (<1000)
- Use lower resolution textures (64-256px)
- Share materials when possible
- Batch similar sprites

### Blending Modes
- **NormalBlending**: Standard transparency
- **AdditiveBlending**: Glowing effects
- **MultiplyBlending**: Shadows, dark effects
- **SubtractiveBlending**: Rare, special effects

### Mobile Considerations
- Limit sprite count (<500)
- Use smaller textures (32-128px)
- Prefer AdditiveBlending (faster on some GPUs)
- Avoid depthWrite entirely
- Use sprite atlases aggressively

### Texture Atlas Benefits
- Single draw call for multiple sprites
- Better GPU cache utilization
- Easier animation
- Smaller total file size

## Related Skills

- `threejs-texture-management` - Texture optimization
- `threejs-particles` - Particle sprites
- `mobile-performance` - Mobile optimization
- `threejs-material-systems` - Material configuration

## References

- Three.js Sprite: https://threejs.org/docs/#api/en/objects/Sprite
- Three.js SpriteMaterial: https://threejs.org/docs/#api/en/materials/SpriteMaterial
- Sprite Examples: https://threejs.org/examples/?q=sprite


## Skill: `threejs-texture-management`
*Source: GameStudio-main*

# Three.js Texture Management

## When to Use

Use this skill when:
- Loading textures for materials
- Optimizing texture memory on mobile
- Creating texture atlases
- Implementing texture streaming
- Managing texture disposal

## Core Principles

1. **Compress Textures**: Use KTX2/Basis for GPU compression
2. **Power of Two**: Use POT dimensions for mipmaps
3. **Texture Atlases**: Combine multiple textures
4. **Lazy Loading**: Load textures on demand
5. **Proper Disposal**: Dispose textures to free memory
6. **Mipmap Management**: Generate/disable based on need

## Implementation

### 1. Texture Loader

```typescript
import * as THREE from 'three';

export class TextureManager {
  private textures = new Map<string, THREE.Texture>();
  private loader = new THREE.TextureLoader();
  private loading = new Map<string, Promise<THREE.Texture>>();

  /**
   * Load texture with caching
   */
  async load(url: string, options?: {
    flipY?: boolean;
    wrapS?: THREE.Wrapping;
    wrapT?: THREE.Wrapping;
    generateMipmaps?: boolean;
    minFilter?: THREE.MinificationTextureFilter;
    magFilter?: THREE.MagnificationTextureFilter;
  }): Promise<THREE.Texture> {
    // Return cached texture
    if (this.textures.has(url)) {
      return this.textures.get(url)!;
    }

    // Return in-progress load
    if (this.loading.has(url)) {
      return this.loading.get(url)!;
    }

    // Start new load
    const promise = new Promise<THREE.Texture>((resolve, reject) => {
      this.loader.load(
        url,
        (texture) => {
          // Apply options
          if (options?.flipY !== undefined) texture.flipY = options.flipY;
          if (options?.wrapS) texture.wrapS = options.wrapS;
          if (options?.wrapT) texture.wrapT = options.wrapT;
          if (options?.minFilter) texture.minFilter = options.minFilter;
          if (options?.magFilter) texture.magFilter = options.magFilter;

          if (options?.generateMipmaps !== undefined) {
            texture.generateMipmaps = options.generateMipmaps;
          }

          texture.needsUpdate = true;

          this.textures.set(url, texture);
          this.loading.delete(url);
          resolve(texture);
        },
        undefined,
        (error) => {
          this.loading.delete(url);
          reject(error);
        }
      );
    });

    this.loading.set(url, promise);
    return promise;
  }

  /**
   * Load multiple textures
   */
  async loadMultiple(urls: string[]): Promise<THREE.Texture[]> {
    return Promise.all(urls.map(url => this.load(url)));
  }

  /**
   * Create texture from canvas
   */
  fromCanvas(canvas: HTMLCanvasElement, id: string): THREE.CanvasTexture {
    const texture = new THREE.CanvasTexture(canvas);
    this.textures.set(id, texture);
    return texture;
  }

  /**
   * Create texture from data
   */
  fromData(
    data: Uint8Array | Float32Array,
    width: number,
    height: number,
    format: THREE.PixelFormat = THREE.RGBAFormat,
    type: THREE.TextureDataType = THREE.UnsignedByteType
  ): THREE.DataTexture {
    const texture = new THREE.DataTexture(data, width, height, format, type);
    texture.needsUpdate = true;
    return texture;
  }

  /**
   * Get cached texture
   */
  get(url: string): THREE.Texture | undefined {
    return this.textures.get(url);
  }

  /**
   * Dispose texture
   */
  dispose(url: string): void {
    const texture = this.textures.get(url);
    if (texture) {
      texture.dispose();
      this.textures.delete(url);
    }
  }

  /**
   * Dispose all textures
   */
  disposeAll(): void {
    this.textures.forEach(texture => texture.dispose());
    this.textures.clear();
  }
}
```

### 2. Compressed Texture Loading

```typescript
import { KTX2Loader } from 'three/examples/jsm/loaders/KTX2Loader';
import { BasisTextureLoader } from 'three/examples/jsm/loaders/BasisTextureLoader';

export class CompressedTextureManager {
  private ktx2Loader: KTX2Loader;
  private basisLoader: BasisTextureLoader;
  private textures = new Map<string, THREE.CompressedTexture>();

  constructor(renderer: THREE.WebGLRenderer, transcoderPath: string) {
    this.ktx2Loader = new KTX2Loader();
    this.ktx2Loader.setTranscoderPath(transcoderPath);
    this.ktx2Loader.detectSupport(renderer);

    this.basisLoader = new BasisTextureLoader();
    this.basisLoader.setTranscoderPath(transcoderPath);
    this.basisLoader.detectSupport(renderer);
  }

  /**
   * Load KTX2 compressed texture
   */
  async loadKTX2(url: string): Promise<THREE.CompressedTexture> {
    if (this.textures.has(url)) {
      return this.textures.get(url)!;
    }

    return new Promise((resolve, reject) => {
      this.ktx2Loader.load(
        url,
        (texture) => {
          this.textures.set(url, texture);
          resolve(texture);
        },
        undefined,
        reject
      );
    });
  }

  /**
   * Load Basis compressed texture
   */
  async loadBasis(url: string): Promise<THREE.CompressedTexture> {
    if (this.textures.has(url)) {
      return this.textures.get(url)!;
    }

    return new Promise((resolve, reject) => {
      this.basisLoader.load(
        url,
        (texture) => {
          this.textures.set(url, texture);
          resolve(texture);
        },
        undefined,
        reject
      );
    });
  }

  dispose(): void {
    this.textures.forEach(texture => texture.dispose());
    this.textures.clear();
    this.ktx2Loader.dispose();
  }
}
```

### 3. Texture Atlas

```typescript
export interface AtlasSprite {
  name: string;
  x: number;
  y: number;
  width: number;
  height: number;
}

export class TextureAtlas {
  private texture: THREE.Texture;
  private sprites = new Map<string, AtlasSprite>();

  constructor(texture: THREE.Texture, sprites: AtlasSprite[]) {
    this.texture = texture;
    sprites.forEach(sprite => this.sprites.set(sprite.name, sprite));
  }

  /**
   * Get UV coordinates for sprite
   */
  getUV(spriteName: string): THREE.Vector4 | undefined {
    const sprite = this.sprites.get(spriteName);
    if (!sprite) return undefined;

    const u = sprite.x / this.texture.image.width;
    const v = sprite.y / this.texture.image.height;
    const uSize = sprite.width / this.texture.image.width;
    const vSize = sprite.height / this.texture.image.height;

    return new THREE.Vector4(u, v, uSize, vSize);
  }

  /**
   * Create sprite material
   */
  createSpriteMaterial(spriteName: string): THREE.SpriteMaterial | undefined {
    const uv = this.getUV(spriteName);
    if (!uv) return undefined;

    const material = new THREE.SpriteMaterial({
      map: this.texture,
    });

    // Adjust UV coordinates
    material.map!.offset.set(uv.x, uv.y);
    material.map!.repeat.set(uv.z, uv.w);

    return material;
  }

  getTexture(): THREE.Texture {
    return this.texture;
  }

  dispose(): void {
    this.texture.dispose();
  }
}
```

### 4. Texture Optimization

```typescript
export class TextureOptimizer {
  /**
   * Resize texture to POT dimensions
   */
  static resizeToPOT(
    texture: THREE.Texture,
    maxSize: number = 2048
  ): THREE.Texture {
    const image = texture.image;
    if (!image) return texture;

    const width = THREE.MathUtils.floorPowerOfTwo(
      Math.min(image.width, maxSize)
    );
    const height = THREE.MathUtils.floorPowerOfTwo(
      Math.min(image.height, maxSize)
    );

    if (width === image.width && height === image.height) {
      return texture;
    }

    const canvas = document.createElement('canvas');
    canvas.width = width;
    canvas.height = height;

    const ctx = canvas.getContext('2d')!;
    ctx.drawImage(image, 0, 0, width, height);

    const resized = new THREE.CanvasTexture(canvas);
    resized.wrapS = texture.wrapS;
    resized.wrapT = texture.wrapT;
    resized.minFilter = texture.minFilter;
    resized.magFilter = texture.magFilter;

    return resized;
  }

  /**
   * Configure for mobile performance
   */
  static optimizeForMobile(texture: THREE.Texture): void {
    // Limit size
    if (texture.image && texture.image.width > 1024) {
      console.warn('Texture too large for mobile:', texture.image.width);
    }

    // Linear filtering is faster
    texture.minFilter = THREE.LinearFilter;
    texture.magFilter = THREE.LinearFilter;

    // Disable mipmaps if not needed
    texture.generateMipmaps = false;

    // Use repeat mode
    texture.wrapS = THREE.RepeatWrapping;
    texture.wrapT = THREE.RepeatWrapping;

    texture.needsUpdate = true;
  }

  /**
   * Compress texture quality
   */
  static compress(texture: THREE.Texture, quality: number = 0.8): THREE.Texture {
    const canvas = document.createElement('canvas');
    canvas.width = texture.image.width;
    canvas.height = texture.image.height;

    const ctx = canvas.getContext('2d')!;
    ctx.drawImage(texture.image, 0, 0);

    // Create compressed version
    const compressed = new THREE.CanvasTexture(canvas);

    return compressed;
  }
}
```

### 5. Texture Streaming

```typescript
export class TextureStreamer {
  private loadQueue: Array<{ url: string; priority: number }> = [];
  private loading = new Set<string>();
  private maxConcurrent = 3;

  /**
   * Add texture to load queue
   */
  enqueue(url: string, priority: number = 0): void {
    this.loadQueue.push({ url, priority });
    this.loadQueue.sort((a, b) => b.priority - a.priority);
    this.processQueue();
  }

  /**
   * Process load queue
   */
  private async processQueue(): Promise<void> {
    while (
      this.loadQueue.length > 0 &&
      this.loading.size < this.maxConcurrent
    ) {
      const item = this.loadQueue.shift()!;

      if (this.loading.has(item.url)) continue;

      this.loading.add(item.url);

      try {
        // Load texture
        await this.loadTexture(item.url);
      } finally {
        this.loading.delete(item.url);
        this.processQueue();
      }
    }
  }

  private async loadTexture(url: string): Promise<THREE.Texture> {
    return new Promise((resolve, reject) => {
      new THREE.TextureLoader().load(url, resolve, undefined, reject);
    });
  }

  clear(): void {
    this.loadQueue = [];
  }
}
```

## Usage Examples

```typescript
// Basic texture loading
const textureManager = new TextureManager();
const diffuseMap = await textureManager.load('/textures/diffuse.jpg', {
  wrapS: THREE.RepeatWrapping,
  wrapT: THREE.RepeatWrapping,
  generateMipmaps: true,
});

// Compressed textures (better for mobile)
const compressedManager = new CompressedTextureManager(
  renderer,
  '/libs/basis/'
);
const compressed = await compressedManager.loadKTX2('/textures/diffuse.ktx2');

// Texture atlas
const atlasTexture = await textureManager.load('/atlas.png');
const atlas = new TextureAtlas(atlasTexture, [
  { name: 'player', x: 0, y: 0, width: 64, height: 64 },
  { name: 'enemy', x: 64, y: 0, width: 64, height: 64 },
]);

const playerMaterial = atlas.createSpriteMaterial('player');

// Optimize for mobile
TextureOptimizer.optimizeForMobile(diffuseMap);

// Cleanup
textureManager.disposeAll();
```

## Checklist

- [ ] Use POT dimensions (256, 512, 1024, 2048)
- [ ] Compress textures (KTX2/Basis) for mobile
- [ ] Limit texture size (1024x1024 max on mobile)
- [ ] Use texture atlases to reduce draw calls
- [ ] Dispose textures when no longer needed
- [ ] Disable mipmaps for UI textures
- [ ] Use LinearFilter instead of nearest for performance
- [ ] Lazy load textures not immediately visible
- [ ] Cache loaded textures
- [ ] Use texture streaming for large worlds

## Common Pitfalls

1. **Non-POT textures with mipmaps**: WebGL warning, no mipmaps generated
2. **Not disposing textures**: Memory leaks
3. **Too many unique textures**: High memory usage
4. **Large texture sizes**: OOM on mobile devices
5. **Loading textures in render loop**: Performance hit
6. **Not using compression**: Larger downloads, more VRAM

## Performance Tips

- Use KTX2 compressed textures (5-10x smaller)
- Limit to 512x512 or 1024x1024 on mobile
- Use texture atlases (reduces draw calls)
- Set `generateMipmaps: false` for UI/sprites
- Use `THREE.LinearFilter` (faster than `THREE.LinearMipmapLinearFilter`)
- Lazy load textures outside viewport
- Pool and reuse textures where possible
- Use `texture.anisotropy = 0` on mobile

## Related Skills

- `threejs-material-systems` - Material setup and optimization
- `mobile-performance` - Mobile-specific optimization
- `threejs-model-loading` - Loading models with textures
- `web3d-asset-pipeline` - Asset loading strategies


## Skill: `web-game-playtest`
*Source: awesome-gamedev-agent-skills-main*

# Browser game playtesting

Prove a short player journey in the running build. Use the project's existing browser tests,
an available browser driver, or the bundled local runner. Keep test data and saves isolated.

## Workflow

1. Find the launch command, actual controls, starting state and expected outcome. Run the
   build and relevant logic tests. Open a self-contained local HTML game offline or start a
   trusted local server bound to loopback. Record the target and viewport. Use a new
   browser context with no personal login.
2. Pick an observable **before → input → after**. Example: score reads 0, move right to
   a pickup, score becomes 1. Include a failure or alternate route, then restart in the
   same tab. Check that one action still counts once. Try holding the activation key on
   a focused button. Native key repeat can produce multiple clicks.
3. Wait for an interactive control or gameplay state. Drive real keys, clicks, taps or drags.
   A canvas element alone can appear before a loader or physics world is ready. Never
   mutate the state under test to force a pass.
4. Capture opening, active play and outcome. Inspect the **whole viewport** for controls
   covering the player, a blank renderer, clipped text and layout jumps. On a short laptop
   (e.g. 1024 × 600) and a phone in both orientations, check that the player can read the
   cues and reach the controls. Touch emulation cannot measure phone GPU speed.
5. Read page exceptions, console errors, failed requests and HTTP failures. Verify the
   state change and the screenshot agree. Report reproduction steps and actual evidence.
   When asked to fix problems, replay the same route on the changed build, then a new one.

## Local runner

From a trusted directory with `playwright` or `@playwright/test` installed, use the absolute
path of this skill's `scripts/playtest.mjs`. Use `--file` for a standalone HTML file. For
a URL start the server first.
If the package is absent, use an available browser tool or an isolated test environment.
Keep test dependencies out of the game's production bundle.

```bash
node scripts/playtest.mjs --file "My Game.html" --plan pickup.json --out offline-01
node scripts/playtest.mjs http://127.0.0.1:5173 --plan pickup.json --out run-01
```

Example `pickup.json` for a game with HTML score and restart controls. Adapt selectors,
values and keys to the actual game. Each output directory must be new.

```json
{
  "viewport": [1280, 720],
  "steps": [
    {"click": "#start"},
    {"expectText": ["#score", "0"]},
    {"capture": "ready"},
    {"down": "ArrowRight"},
    {"expectText": ["#score", "1"]},
    {"up": "ArrowRight"},
    {"capture": "pickup"},
    {"click": "#retry"},
    {"expectText": ["#score", "0"]},
    {"capture": "reset"}
  ]
}
```

For canvas coordinates, continuous gestures, state hooks or CI read
[browser plans](references/browser-plans.md). Add `--video` to inspect movement between
captures in a silent WebM. Use the project's tests for multitouch, iframes or pointer lock.

## Verify

Exit 0 means the plan finished with no captured browser errors, 1 means a browser or test
failure, 2 means setup or plan error. Read `report.json` and open the PNGs even on success.
Replay a route with the saved `plan.json` in a new directory. The report records the browser
version and target, excluding the URL query and fragment. Offline mode also records the HTML
file’s SHA-256 and flags requests for other local files. Use a loopback server for a
multi-file build. Keep game data, plans, logs and recordings private. Inspect the pixels
yourself. On failure check `failedStep` and `_failure.png` if available.
Provide the evidence path, limitations and the first failed
interaction. Stop only the local servers you started.

## Gotchas

- **A test passes without moving** → it asserted an already true value. Establish the
  starting state, trigger a different outcome and test the inverse on restart.
- **Taps miss on high DPI** → use the on-screen canvas rectangle. Its drawing buffer can
  be much larger. Avoid screen coordinates tied to one viewport.
- **A held key does nothing** → check focus, overlays and pause state. Use `down` through
  a state transition and `up` after it. A single `press` may fall between update ticks.
- **Every test saves a black frame** → confirm the renderer and context, inspect page
  errors and compare a headed run if available. A successful JS assertion cannot prove rendering.
- **A local page loads remote content** → test a standalone file in offline mode to detect
  network dependencies. In server mode only the initial URL is restricted to loopback.
  Neither mode is a sandbox. Use a trusted build.

## Version notes

Last verified 2026-12-14 with Node.js 24 and Playwright 1.66. The runner needs Node 22+,
one of those packages and its Chromium browser or installed Chrome or Edge.
[Playwright input](https://playwright.dev/docs/input) ·
[Video](https://playwright.dev/docs/videos) ·
[Locators](https://playwright.dev/docs/locators) ·
[Browser contexts](https://playwright.dev/docs/browser-contexts)
