<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>Matsadarooms</title>
    <style>
        :root {
            --bg: #0a0a0a;
        }
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            background: #000;
            overflow: hidden;
            touch-action: manipulation;
            -webkit-touch-callout: none;
            -webkit-user-select: none;
            user-select: none;
            font-family: 'Courier New', monospace;
            height: 100vh;
            width: 100vw;
            position: fixed;
        }
        #game-container {
            position: relative;
            width: 100%;
            height: 100%;
        }
        canvas {
            display: block;
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
        }
        /* VHS Overlay */
        #vhs-overlay {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 10;
            background: repeating-linear-gradient(0deg,
                    rgba(0, 0, 0, 0.03) 0px,
                    rgba(255, 255, 255, 0.015) 1px,
                    rgba(0, 0, 0, 0.03) 2px,
                    rgba(0, 0, 0, 0) 3px);
            animation: scanlines 0.1s linear infinite;
        }
        #vhs-overlay::after {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: radial-gradient(ellipse at center, rgba(0, 0, 0, 0) 55%, rgba(0, 0, 0, 0.55) 100%);
            animation: vignettePulse 4s ease-in-out infinite;
        }
        #film-grain {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 11;
            opacity: 0.25;
            background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.85' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='1'/%3E%3C/svg%3E");
            background-size: 200px 200px;
            animation: grain 0.5s steps(3) infinite;
        }
        @keyframes scanlines {
            0% {
                transform: translateY(0);
            }
            100% {
                transform: translateY(3px);
            }
        }
        @keyframes grain {
            0%,
            100% {
                transform: translate(0, 0);
            }
            33% {
                transform: translate(-2px, 1px);
            }
            66% {
                transform: translate(1px, -2px);
            }
        }
        @keyframes vignettePulse {
            0%,
            100% {
                opacity: 0.7;
            }
            50% {
                opacity: 0.85;
            }
        }
        /* Chromatic aberration edges */
        #chroma-overlay {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 9;
            box-shadow:
                inset 3px 0 0 rgba(255, 50, 50, 0.06),
                inset -3px 0 0 rgba(50, 150, 255, 0.06);
        }
        /* UI Layer */
        #ui-layer {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 20;
        }
        #title-display {
            position: absolute;
            top: 15px;
            left: 50%;
            transform: translateX(-50%);
            color: #c8c8c0;
            font-size: clamp(14px, 3vw, 22px);
            letter-spacing: 3px;
            text-shadow: 0 0 15px #a08060, 0 0 3px #000;
            font-weight: bold;
            text-align: center;
            pointer-events: none;
        }
        #floor-indicator {
            position: absolute;
            top: 55px;
            left: 50%;
            transform: translateX(-50%);
            color: #b0b0a0;
            font-size: clamp(11px, 2.2vw, 16px);
            letter-spacing: 2px;
            text-shadow: 0 0 8px #ff990055, 0 0 2px #000;
            pointer-events: none;
        }
        #objective-text {
            position: absolute;
            bottom: 130px;
            left: 50%;
            transform: translateX(-50%);
            color: #ddc090;
            font-size: clamp(10px, 2vw, 14px);
            letter-spacing: 1px;
            text-shadow: 0 0 10px #ffaa0066, 0 0 3px #000;
            pointer-events: none;
            text-align: center;
            animation: objectiveGlow 2s ease-in-out infinite;
        }
        @keyframes objectiveGlow {
            0%,
            100% {
                opacity: 0.7;
            }
            50% {
                opacity: 1;
            }
        }
        /* Crosshair */
        #crosshair {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 20px;
            height: 20px;
            pointer-events: none;
            opacity: 0.5;
        }
        #crosshair::before,
        #crosshair::after {
            content: '';
            position: absolute;
            background: #ffffff88;
        }
        #crosshair::before {
            width: 2px;
            height: 100%;
            left: 50%;
            transform: translateX(-50%);
        }
        #crosshair::after {
            height: 2px;
            width: 100%;
            top: 50%;
            transform: translateY(-50%);
        }
        /* Controls */
        #controls-container {
            position: absolute;
            bottom: 15px;
            left: 0;
            width: 100%;
            pointer-events: all;
            z-index: 30;
            display: flex;
            justify-content: space-between;
            align-items: flex-end;
            padding: 0 15px;
        }
        #dpad {
            display: grid;
            grid-template-areas:
                '. up .'
                'left center right'
                '. down .';
            grid-template-columns: 55px 55px 55px;
            grid-template-rows: 55px 55px 55px;
            gap: 3px;
        }
        .dpad-btn {
            width: 50px;
            height: 50px;
            border-radius: 10px;
            background: rgba(255, 255, 255, 0.08);
            border: 1.5px solid rgba(255, 255, 255, 0.2);
            color: #ccc;
            font-size: 20px;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            -webkit-tap-highlight-color: transparent;
            touch-action: manipulation;
            transition: background 0.1s;
        }
        .dpad-btn:active {
            background: rgba(255, 255, 255, 0.25);
            border-color: rgba(255, 255, 255, 0.5);
        }
        #btn-up {
            grid-area: up;
        }
        #btn-down {
            grid-area: down;
        }
        #btn-left {
            grid-area: left;
        }
        #btn-right {
            grid-area: right;
        }
        #btn-center {
            grid-area: center;
            background: transparent;
            border: none;
            pointer-events: none;
        }
        #right-buttons {
            display: flex;
            flex-direction: column;
            gap: 10px;
            align-items: center;
        }
        #btn-crouch {
            width: 60px;
            height: 60px;
            border-radius: 50%;
            background: rgba(255, 180, 50, 0.15);
            border: 2px solid rgba(255, 180, 50, 0.4);
            color: #ffb832;
            font-size: 13px;
            font-weight: bold;
            cursor: pointer;
            letter-spacing: 1px;
            -webkit-tap-highlight-color: transparent;
            touch-action: manipulation;
            transition: all 0.1s;
            text-shadow: 0 0 6px #ff9900;
        }
        #btn-crouch:active,
        #btn-crouch.active {
            background: rgba(255, 180, 50, 0.35);
            border-color: rgba(255, 180, 50, 0.8);
            box-shadow: 0 0 20px rgba(255, 150, 0, 0.4);
        }
        #flashlight-indicator {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            background: rgba(255, 255, 200, 0.2);
            border: 2px solid rgba(255, 255, 200, 0.5);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 18px;
            box-shadow: 0 0 15px rgba(255, 255, 150, 0.3);
            animation: flPulse 1.5s ease-in-out infinite;
        }
        @keyframes flPulse {
            0%,
            100% {
                box-shadow: 0 0 15px rgba(255, 255, 150, 0.3);
            }
            50% {
                box-shadow: 0 0 30px rgba(255, 255, 150, 0.6);
            }
        }
        #look-area {
            position: absolute;
            top: 0;
            right: 0;
            width: 45%;
            height: 65%;
            pointer-events: all;
            z-index: 25;
            cursor: grab;
        }
        #look-area:active {
            cursor: grabbing;
        }
        /* Game Over / Victory overlay */
        #message-overlay {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: all;
            z-index: 40;
            display: none;
            align-items: center;
            justify-content: center;
            flex-direction: column;
        }
        #message-overlay.show {
            display: flex;
        }
        #message-box {
            background: rgba(0, 0, 0, 0.85);
            border: 2px solid;
            padding: 30px 25px;
            text-align: center;
            border-radius: 5px;
            max-width: 90vw;
        }
        #message-title {
            font-size: clamp(20px, 5vw, 36px);
            letter-spacing: 4px;
            margin-bottom: 10px;
        }
        #message-subtitle {
            font-size: clamp(12px, 2.5vw, 16px);
            color: #aaa;
            margin-bottom: 20px;
        }
        #btn-restart {
            padding: 12px 30px;
            font-size: 16px;
            background: rgba(255, 255, 255, 0.1);
            border: 1.5px solid rgba(255, 255, 255, 0.5);
            color: #fff;
            cursor: pointer;
            letter-spacing: 2px;
            border-radius: 3px;
            transition: all 0.2s;
        }
        #btn-restart:hover {
            background: rgba(255, 255, 255, 0.25);
            border-color: #fff;
        }
        /* Glitch effect */
        .glitch-active {
            animation: glitch 0.3s ease-out;
        }
        @keyframes glitch {
            0% {
                transform: translate(4px, -2px);
                filter: hue-rotate(20deg) brightness(1.3);
            }
            25% {
                transform: translate(-6px, 3px);
                filter: hue-rotate(-30deg) brightness(0.7);
            }
            50% {
                transform: translate(2px, -5px);
                filter: hue-rotate(40deg) brightness(1.5);
            }
            75% {
                transform: translate(-3px, 1px);
                filter: hue-rotate(-15deg);
            }
            100% {
                transform: translate(0, 0);
                filter: none;
            }
        }
        @media (max-width: 600px) {
            #dpad {
                grid-template-columns: 42px 42px 42px;
                grid-template-rows: 42px 42px 42px;
                gap: 2px;
            }
            .dpad-btn {
                width: 38px;
                height: 38px;
                font-size: 16px;
                border-radius: 8px;
            }
            #btn-crouch {
                width: 48px;
                height: 48px;
                font-size: 11px;
            }
            #flashlight-indicator {
                width: 32px;
                height: 32px;
                font-size: 14px;
            }
            #look-area {
                width: 50%;
                height: 60%;
            }
        }
    </style>
</head>
<body>
    <div id="game-container">
        <canvas id="game-canvas"></canvas>
        <div id="vhs-overlay"></div>
        <div id="film-grain"></div>
        <div id="chroma-overlay"></div>
        <div id="ui-layer">
            <div id="title-display">MATSADAROOMS</div>
            <div id="floor-indicator">LANTAI 1</div>
            <div id="crosshair"></div>
            <div id="objective-text">▲ Temukan Pintu Bercahaya di Lantai 3 ▲</div>
            <div id="controls-container">
                <div id="dpad">
                    <button class="dpad-btn" id="btn-up">▲</button>
                    <button class="dpad-btn" id="btn-left">◄</button>
                    <div id="btn-center"></div>
                    <button class="dpad-btn" id="btn-right">►</button>
                    <button class="dpad-btn" id="btn-down">▼</button>
                </div>
                <div id="right-buttons">
                    <div id="flashlight-indicator">🔦</div>
                    <button id="btn-crouch">JONGKOK</button>
                </div>
            </div>
            <div id="look-area"></div>
        </div>
        <div id="message-overlay">
            <div id="message-box">
                <div id="message-title"></div>
                <div id="message-subtitle"></div>
                <button id="btn-restart">MAIN LAGI</button>
            </div>
        </div>
    </div>

    <script type="importmap">
        {
            "imports": {
                "three": "https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js"
            }
        }
    </script>

    <script type="module">
        import * as THREE from 'three';

        // ==================== DOM ELEMENTS ====================
        const canvas = document.getElementById('game-canvas');
        const container = document.getElementById('game-container');
        const floorIndicator = document.getElementById('floor-indicator');
        const messageOverlay = document.getElementById('message-overlay');
        const messageTitle = document.getElementById('message-title');
        const messageSubtitle = document.getElementById('message-subtitle');
        const btnRestart = document.getElementById('btn-restart');
        const btnCrouch = document.getElementById('btn-crouch');
        const lookArea = document.getElementById('look-area');
        const vhsOverlay = document.getElementById('vhs-overlay');
        const gameContainer = document.getElementById('game-container');

        // ==================== THREE.JS SETUP ====================
        const renderer = new THREE.WebGLRenderer({ canvas, antialias: false, alpha: false });
        renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
        renderer.setSize(window.innerWidth, window.innerHeight);
        renderer.shadowMap.enabled = true;
        renderer.shadowMap.type = THREE.PCFSoftShadowMap;
        renderer.toneMapping = THREE.ACESFilmicToneMapping;
        renderer.toneMappingExposure = 0.7;
        renderer.outputColorSpace = THREE.SRGBColorSpace;

        const scene = new THREE.Scene();
        scene.background = new THREE.Color(0x0a0a08);
        scene.fog = new THREE.FogExp2(0x0a0a08, 0.0008);

        const camera = new THREE.PerspectiveCamera(72, window.innerWidth / window.innerHeight, 0.3, 60);
        camera.position.set(2, 1.6, 2);
        camera.rotation.order = 'YXZ';

        // ==================== AUDIO SYSTEM ====================
        let audioCtx = null;
        let ambientOsc = null;
        let ambientGain = null;
        let heartbeatOsc = null;
        let heartbeatGain = null;

        function initAudio() {
            if (!audioCtx) {
                try {
                    audioCtx = new(window.AudioContext || window.webkitAudioContext)();
                    // Ambient drone
                    ambientGain = audioCtx.createGain();
                    ambientGain.gain.value = 0.06;
                    ambientGain.connect(audioCtx.destination);
                    ambientOsc = audioCtx.createOscillator();
                    ambientOsc.type = 'sine';
                    ambientOsc.frequency.value = 55;
                    ambientOsc.connect(ambientGain);
                    ambientOsc.start();
                    // Heartbeat
                    heartbeatGain = audioCtx.createGain();
                    heartbeatGain.gain.value = 0;
                    heartbeatGain.connect(audioCtx.destination);
                    heartbeatOsc = audioCtx.createOscillator();
                    heartbeatOsc.type = 'sine';
                    heartbeatOsc.frequency.value = 40;
                    heartbeatOsc.connect(heartbeatGain);
                    heartbeatOsc.start();
                } catch (e) {
                    console.log('Audio init failed:', e);
                }
            }
        }

        function setHeartbeat(intensity) {
            if (heartbeatGain) {
                heartbeatGain.gain.value = Math.min(intensity, 0.25);
                if (heartbeatOsc && intensity > 0.01) {
                    heartbeatOsc.frequency.value = 35 + intensity * 60;
                }
            }
        }

        // ==================== LIGHTING ====================
        const ambientLight = new THREE.AmbientLight(0x1a1a15, 0.4);
        scene.add(ambientLight);

        const dimFillLight = new THREE.AmbientLight(0x2a2a20, 0.25);
        scene.add(dimFillLight);

        // Overhead fluorescent lights (will be placed per floor)
        const fluorescentLights = [];
        const flickerGroups = [];

        function createFluorescentLight(x, y, z) {
            const group = new THREE.Group();
            const fixture = new THREE.Mesh(
                new THREE.BoxGeometry(1.2, 0.1, 0.2),
                new THREE.MeshStandardMaterial({ color: 0xcccccc, roughness: 0.5, metalness: 0.6 })
            );
            group.add(fixture);
            const bulb = new THREE.Mesh(
                new THREE.BoxGeometry(1.0, 0.05, 0.12),
                new THREE.MeshStandardMaterial({ color: 0xffffff, emissive: 0xffffcc, emissiveIntensity: 1.5,
                    roughness: 0.1 })
            );
            bulb.position.y = -0.06;
            group.add(bulb);
            const pointLight = new THREE.PointLight(0xfff8e8, 8, 10, 1.5);
            pointLight.position.y = -0.15;
            pointLight.castShadow = true;
            pointLight.shadow.mapSize.width = 256;
            pointLight.shadow.mapSize.height = 256;
            pointLight.shadow.camera.near = 0.1;
            pointLight.shadow.camera.far = 20;
            group.add(pointLight);
            group.position.set(x, y, z);
            group.userData = { pointLight, baseIntensity: 8, flickerOffset: Math.random() * Math.PI * 2 };
            scene.add(group);
            fluorescentLights.push(group);
            flickerGroups.push(group);
            return group;
        }

        // ==================== MATERIALS ====================
        const wallMatLower = new THREE.MeshStandardMaterial({ color: 0x3d5a4b, roughness: 0.7, metalness: 0.05 }); // Green
        const wallMatUpper = new THREE.MeshStandardMaterial({ color: 0xe8e0d5, roughness: 0.75, metalness: 0.02 }); // Cream
        const floorMat = new THREE.MeshStandardMaterial({ color: 0xb8b0a0, roughness: 0.6, metalness: 0.05 }); // Tile
        const ceilingMat = new THREE.MeshStandardMaterial({ color: 0xd5d0c8, roughness: 0.8, metalness: 0.01 });
        const doorMat = new THREE.MeshStandardMaterial({ color: 0x5a3d2b, roughness: 0.5, metalness: 0.1 });
        const stairMat = new THREE.MeshStandardMaterial({ color: 0x9a8a7a, roughness: 0.55, metalness: 0.08 });
        const pillarMat = new THREE.MeshStandardMaterial({ color: 0xc5bfb5, roughness: 0.6, metalness: 0.04 });
        const exitDoorMat = new THREE.MeshStandardMaterial({
            color: 0xffd700,
            roughness: 0.1,
            metalness: 0.3,
            emissive: 0xffaa00,
            emissiveIntensity: 3
        });

        // ==================== BUILDING CONSTRUCTION ====================
        const BUILDING_LENGTH = 28;
        const BUILDING_WIDTH = 12;
        const CORRIDOR_WIDTH = 3;
        const FLOOR_HEIGHT = 4;
        const WALL_THICKNESS = 0.25;
        const ROOM_DEPTH = 4.2;

        const wallColliders = [];
        const floorSurfaces = []; // { y, minX, maxX, minZ, maxZ }
        const stairZones = []; // { x, zStart, zEnd, floorFrom, floorTo, direction }

        function addWallCollider(minX, minY, maxX, maxY, minZ, maxZ) {
            wallColliders.push({
                minX: Math.min(minX, maxX),
                maxX: Math.max(minX, maxX),
                minY: Math.min(minY, maxY),
                maxY: Math.max(minY, maxY),
                minZ: Math.min(minZ, maxZ),
                maxZ: Math.max(minZ, maxZ),
            });
        }

        function createWall(x, y, z, w, h, d, material) {
            const geo = new THREE.BoxGeometry(w, h, d);
            const mesh = new THREE.Mesh(geo, material);
            mesh.position.set(x, y, z);
            mesh.castShadow = true;
            mesh.receiveShadow = true;
            scene.add(mesh);
            const hw = w / 2,
                hh = h / 2,
                hd = d / 2;
            addWallCollider(x - hw, y - hh, x + hw, y + hh, z - hd, z + hd);
            return mesh;
        }

        function createFloor(y, minX, maxX, minZ, maxZ) {
            const w = maxX - minX;
            const d = maxZ - minZ;
            const geo = new THREE.PlaneGeometry(w, d);
            const mesh = new THREE.Mesh(geo, floorMat);
            mesh.rotation.x = -Math.PI / 2;
            mesh.position.set((minX + maxX) / 2, y, (minZ + maxZ) / 2);
            mesh.receiveShadow = true;
            scene.add(mesh);
            floorSurfaces.push({ y, minX, maxX, minZ, maxZ });
            return mesh;
        }

        function createCeiling(y, minX, maxX, minZ, maxZ) {
            const w = maxX - minX;
            const d = maxZ - minZ;
            const geo = new THREE.PlaneGeometry(w, d);
            const mesh = new THREE.Mesh(geo, ceilingMat);
            mesh.rotation.x = Math.PI / 2;
            mesh.position.set((minX + maxX) / 2, y, (minZ + maxZ) / 2);
            mesh.receiveShadow = true;
            scene.add(mesh);
            return mesh;
        }

        function createDoorway(x, y, z, rotY, hasDoor = false) {
            const doorGroup = new THREE.Group();
            doorGroup.position.set(x, y, z);
            doorGroup.rotation.y = rotY;
            // Frame
            const frameH = 2.2;
            const frameW = 1.1;
            const frameD = 0.2;
            // Left pillar
            const leftFrame = new THREE.Mesh(
                new THREE.BoxGeometry(0.12, frameH, frameD),
                pillarMat
            );
            leftFrame.position.set(-frameW / 2, frameH / 2, 0);
            doorGroup.add(leftFrame);
            // Right pillar
            const rightFrame = new THREE.Mesh(
                new THREE.BoxGeometry(0.12, frameH, frameD),
                pillarMat
            );
            rightFrame.position.set(frameW / 2, frameH / 2, 0);
            doorGroup.add(rightFrame);
            // Top
            const topFrame = new THREE.Mesh(
                new THREE.BoxGeometry(frameW + 0.12, 0.15, frameD),
                pillarMat
            );
            topFrame.position.set(0, frameH, 0);
            doorGroup.add(topFrame);
            // Optional door
            if (hasDoor) {
                const doorGeo = new THREE.BoxGeometry(frameW - 0.08, frameH - 0.1, 0.06);
                const doorMesh = new THREE.Mesh(doorGeo, doorMat);
                doorMesh.position.set(0, (frameH - 0.1) / 2, 0.03);
                doorMesh.castShadow = true;
                doorGroup.add(doorMesh);
                // Add door collider
                const worldPos = new THREE.Vector3();
                doorMesh.getWorldPosition(worldPos);
                const hw = (frameW - 0.08) / 2;
                const hh = (frameH - 0.1) / 2;
                const hd = 0.03;
                // We'll add collider after group is added to scene
                doorGroup.userData = {
                    doorCollider: true,
                    doorHW: hw,
                    doorHH: hh,
                    doorHD: hd,
                    doorLocalPos: doorMesh.position.clone(),
                    rotY
                };
            }
            scene.add(doorGroup);
            return doorGroup;
        }

        function buildFloor(floorIndex, yBase) {
            const halfW = BUILDING_WIDTH / 2;
            const halfL = BUILDING_LENGTH / 2;
            const yFloor = yBase;
            const yCeil = yBase + FLOOR_HEIGHT;

            // Floor slab
            createFloor(yFloor, -halfW, halfW, -halfL, halfL);
            // Ceiling
            createCeiling(yCeil, -halfW, halfW, -halfL, halfL);

            // Outer walls (long sides)
            createWall(0, yBase + FLOOR_HEIGHT / 2, -halfL, BUILDING_WIDTH, FLOOR_HEIGHT, WALL_THICKNESS, wallMatLower);
            createWall(0, yBase + FLOOR_HEIGHT / 2, halfL, BUILDING_WIDTH, FLOOR_HEIGHT, WALL_THICKNESS, wallMatLower);

            // Outer walls (short sides)
            createWall(-halfW, yBase + FLOOR_HEIGHT / 2, 0, WALL_THICKNESS, FLOOR_HEIGHT, BUILDING_LENGTH, wallMatLower);
            createWall(halfW, yBase + FLOOR_HEIGHT / 2, 0, WALL_THICKNESS, FLOOR_HEIGHT, BUILDING_LENGTH, wallMatLower);

            // Corridor walls (dividing rooms from corridor)
            const roomWallZ1 = -CORRIDOR_WIDTH / 2;
            const roomWallZ2 = CORRIDOR_WIDTH / 2;

            // Left side rooms (negative X side, between -halfW and -corridor edge)
            const leftCorridorEdge = -CORRIDOR_WIDTH / 2;
            const leftOuterEdge = -halfW;
            const leftRoomCenter = (leftCorridorEdge + leftOuterEdge) / 2;
            const leftRoomWidth = Math.abs(leftCorridorEdge - leftOuterEdge);

            // Create rooms on left side
            const roomLengths = [6, 7, 7, 6]; // 4 rooms along the length
            let zStart = -halfL;
            for (let i = 0; i < roomLengths.length; i++) {
                const rLen = roomLengths[i];
                const zEnd = zStart + rLen;
                const zMid = (zStart + zEnd) / 2;
                // Room floor (same as main floor but marked)
                // Wall separating room from corridor
                if (i < roomLengths.length - 1 || zEnd < halfL - 0.5) {
                    createWall(leftCorridorEdge, yBase + FLOOR_HEIGHT / 2, zEnd, WALL_THICKNESS, FLOOR_HEIGHT, 0.01,
                    wallMatLower);
                }
                // Doorway into room (some have doors, some open)
                const doorwayZ = zMid;
                const hasDoor = Math.random() > 0.35;
                const doorGroup = createDoorway(leftCorridorEdge, yBase + 1.1, doorwayZ, 0, hasDoor);
                if (hasDoor && doorGroup.userData && doorGroup.userData.doorCollider) {
                    const ud = doorGroup.userData;
                    const worldX = leftCorridorEdge;
                    const worldZ = doorwayZ;
                    const cosR = Math.cos(ud.rotY);
                    const sinR = Math.sin(ud.rotY);
                    const cx = worldX + ud.doorLocalPos.x * cosR - ud.doorLocalPos.z * sinR;
                    const cz = worldZ + ud.doorLocalPos.x * sinR + ud.doorLocalPos.z * cosR;
                    addWallCollider(cx - ud.doorHW, yBase + 0.05, cx + ud.doorHW, yBase + 2.1, cz - ud.doorHD, cz + ud
                        .doorHD);
                }
                zStart = zEnd;
            }

            // Right side rooms
            const rightCorridorEdge = CORRIDOR_WIDTH / 2;
            const rightOuterEdge = halfW;
            zStart = -halfL;
            for (let i = 0; i < roomLengths.length; i++) {
                const rLen = roomLengths[i];
                const zEnd = zStart + rLen;
                const zMid = (zStart + zEnd) / 2;
                if (i < roomLengths.length - 1 || zEnd < halfL - 0.5) {
                    createWall(rightCorridorEdge, yBase + FLOOR_HEIGHT / 2, zEnd, WALL_THICKNESS, FLOOR_HEIGHT, 0.01,
                    wallMatLower);
                }
                const hasDoor = Math.random() > 0.3;
                const doorGroup = createDoorway(rightCorridorEdge, yBase + 1.1, zMid, Math.PI, hasDoor);
                if (hasDoor && doorGroup.userData && doorGroup.userData.doorCollider) {
                    const ud = doorGroup.userData;
                    const worldX = rightCorridorEdge;
                    const worldZ = zMid;
                    const cx = worldX + ud.doorLocalPos.x;
                    const cz = worldZ + ud.doorLocalPos.z;
                    addWallCollider(cx - ud.doorHW, yBase + 0.05, cx + ud.doorHW, yBase + 2.1, cz - ud.doorHD, cz + ud
                        .doorHD);
                }
                zStart = zEnd;
            }

            // Fluorescent lights in corridor
            for (let z = -halfL + 3; z < halfL - 2; z += 4.5) {
                createFluorescentLight(0, yCeil - 0.25, z);
            }
            // Some lights in rooms
            for (let z = -halfL + 2; z < halfL - 2; z += 7) {
                createFluorescentLight(leftRoomCenter, yCeil - 0.25, z);
                createFluorescentLight(-leftRoomCenter, yCeil - 0.25, z);
            }

            // Pillars in corridor
            for (let z = -halfL + 1.5; z < halfL - 1; z += 5) {
                const pillarGeo = new THREE.BoxGeometry(0.3, FLOOR_HEIGHT, 0.3);
                const pillarL = new THREE.Mesh(pillarGeo, pillarMat);
                pillarL.position.set(leftCorridorEdge + 0.15, yBase + FLOOR_HEIGHT / 2, z);
                pillarL.castShadow = true;
                pillarL.receiveShadow = true;
                scene.add(pillarL);
                addWallCollider(
                    pillarL.position.x - 0.15, yBase,
                    pillarL.position.x + 0.15, yBase + FLOOR_HEIGHT,
                    pillarL.position.z - 0.15, pillarL.position.z + 0.15
                );
                const pillarR = new THREE.Mesh(pillarGeo, pillarMat);
                pillarR.position.set(rightCorridorEdge - 0.15, yBase + FLOOR_HEIGHT / 2, z);
                pillarR.castShadow = true;
                pillarR.receiveShadow = true;
                scene.add(pillarR);
                addWallCollider(
                    pillarR.position.x - 0.15, yBase,
                    pillarR.position.x + 0.15, yBase + FLOOR_HEIGHT,
                    pillarR.position.z - 0.15, pillarR.position.z + 0.15
                );
            }

            return { yFloor, yCeil, leftCorridorEdge, rightCorridorEdge, halfL, halfW };
        }

        // Build all 3 floors
        const floorData = [];
        for (let f = 0; f < 3; f++) {
            floorData.push(buildFloor(f, f * FLOOR_HEIGHT));
        }

        // ==================== STAIRS ====================
        // Stairs Floor 1 -> Floor 2 at north end (z = +halfL area)
        function createStairs(yBase, zStart, zEnd, xCenter, goingUp) {
            const steps = 12;
            const stepDepth = Math.abs(zEnd - zStart) / steps;
            const stepHeight = FLOOR_HEIGHT / steps;
            const stairWidth = 2.5;
            for (let i = 0; i < steps; i++) {
                const z = zStart + (i + 0.5) * stepDepth * (goingUp ? 1 : -1);
                const y = yBase + i * stepHeight + stepHeight / 2;
                const geo = new THREE.BoxGeometry(stairWidth, stepHeight, stepDepth);
                const mesh = new THREE.Mesh(geo, stairMat);
                mesh.position.set(xCenter, y, z);
                mesh.castShadow = true;
                mesh.receiveShadow = true;
                scene.add(mesh);
                // Add stair collider
                const hs = stairWidth / 2;
                const hd = stepDepth / 2;
                const hh = stepHeight / 2;
                addWallCollider(xCenter - hs, y - hh, xCenter + hs, y + hh, z - hd, z + hd);
            }
            // Stair zone for player transition
            stairZones.push({
                x: xCenter,
                zStart: Math.min(zStart, zEnd),
                zEnd: Math.max(zStart, zEnd),
                yStart: yBase,
                yEnd: yBase + FLOOR_HEIGHT,
                floorFrom: Math.round(yBase / FLOOR_HEIGHT),
                floorTo: Math.round((yBase + FLOOR_HEIGHT) / FLOOR_HEIGHT),
                goingUp,
                width: stairWidth,
            });
        }

        // Stairs Floor 1 -> 2 at north end (z positive)
        const stair1X = 0;
        const stair1ZStart = BUILDING_LENGTH / 2 - 4;
        const stair1ZEnd = BUILDING_LENGTH / 2 + 0.8;
        createStairs(0, stair1ZStart, stair1ZEnd, stair1X, true);

        // Stairs Floor 2 -> 3 at south end (z negative)
        const stair2X = 0;
        const stair2ZStart = -BUILDING_LENGTH / 2 + 4;
        const stair2ZEnd = -BUILDING_LENGTH / 2 - 0.8;
        createStairs(FLOOR_HEIGHT, stair2ZStart, stair2ZEnd, stair2X, true);

        // ==================== EXIT DOOR (Floor 3, north end) ====================
        const exitDoorY = FLOOR_HEIGHT * 2 + 1.1;
        const exitDoorZ = BUILDING_LENGTH / 2 - 0.3;
        const exitDoorX = 0;
        const exitDoorGroup = new THREE.Group();
        exitDoorGroup.position.set(exitDoorX, exitDoorY, exitDoorZ);
        const exitFrameGeo = new THREE.BoxGeometry(1.4, 2.5, 0.2);
        const exitFrame = new THREE.Mesh(exitFrameGeo, new THREE.MeshStandardMaterial({
            color: 0xffcc44,
            roughness: 0.2,
            metalness: 0.5,
            emissive: 0xffaa00,
            emissiveIntensity: 2
        }));
        exitDoorGroup.add(exitFrame);
        const exitGlowGeo = new THREE.PlaneGeometry(1.1, 2.2);
        const exitGlow = new THREE.Mesh(exitGlowGeo, new THREE.MeshBasicMaterial({
            color: 0xffffff,
            transparent: true,
            opacity: 0.9,
            side: THREE.DoubleSide
        }));
        exitGlow.position.z = 0.11;
        exitDoorGroup.add(exitGlow);
        const exitPointLight = new THREE.PointLight(0xffdd88, 20, 12, 2);
        exitPointLight.position.set(0, 0, 0.5);
        exitDoorGroup.add(exitPointLight);
        const exitPointLight2 = new THREE.PointLight(0xffffff, 8, 8, 2);
        exitPointLight2.position.set(0, 0, 1.5);
        exitDoorGroup.add(exitPointLight2);
        scene.add(exitDoorGroup);
        // Glowing particles around exit
        const exitParticlesGeo = new THREE.BufferGeometry();
        const exitParticlesCount = 80;
        const exitParticlesPos = new Float32Array(exitParticlesCount * 3);
        for (let i = 0; i < exitParticlesCount; i++) {
            exitParticlesPos[i * 3] = (Math.random() - 0.5) * 3;
            exitParticlesPos[i * 3 + 1] = (Math.random() - 0.5) * 3.5;
            exitParticlesPos[i * 3 + 2] = Math.random() * 2;
        }
        exitParticlesGeo.setAttribute('position', new THREE.BufferAttribute(exitParticlesPos, 3));
        const exitParticlesMat = new THREE.PointsMaterial({
            color: 0xffffcc,
            size: 0.08,
            transparent: true,
            opacity: 0.7,
            blending: THREE.AdditiveBlending,
            depthWrite: false,
        });
        const exitParticles = new THREE.Points(exitParticlesGeo, exitParticlesMat);
        exitDoorGroup.add(exitParticles);

        // ==================== ANOMALY CREATURE ====================
        const anomalyGroup = new THREE.Group();
        const anomalyBodyGeo = new THREE.CylinderGeometry(0.25, 0.35, 2.2, 8);
        const anomalyBodyMat = new THREE.MeshStandardMaterial({
            color: 0x050505,
            roughness: 0.15,
            metalness: 0.1,
        });
        const anomalyBody = new THREE.Mesh(anomalyBodyGeo, anomalyBodyMat);
        anomalyBody.position.y = 1.1;
        anomalyBody.castShadow = true;
        anomalyGroup.add(anomalyBody);

        const anomalyHeadGeo = new THREE.SphereGeometry(0.2, 6, 4);
        const anomalyHead = new THREE.Mesh(anomalyHeadGeo, anomalyBodyMat);
        anomalyHead.position.y = 2.35;
        anomalyHead.scale.set(1, 1.3, 1);
        anomalyGroup.add(anomalyHead);

        // Long arms
        const armGeo = new THREE.CylinderGeometry(0.06, 0.1, 1.6, 6);
        const leftArm = new THREE.Mesh(armGeo, anomalyBodyMat);
        leftArm.position.set(0.35, 1.7, 0);
        leftArm.rotation.z = 0.3;
        leftArm.castShadow = true;
        anomalyGroup.add(leftArm);
        const rightArm = new THREE.Mesh(armGeo, anomalyBodyMat);
        rightArm.position.set(-0.35, 1.7, 0);
        rightArm.rotation.z = -0.3;
        rightArm.castShadow = true;
        anomalyGroup.add(rightArm);

        // Long legs
        const legGeo = new THREE.CylinderGeometry(0.08, 0.12, 1.5, 6);
        const leftLeg = new THREE.Mesh(legGeo, anomalyBodyMat);
        leftLeg.position.set(0.15, 0.15, 0);
        leftLeg.castShadow = true;
        anomalyGroup.add(leftLeg);
        const rightLeg = new THREE.Mesh(legGeo, anomalyBodyMat);
        rightLeg.position.set(-0.15, 0.15, 0);
        rightLeg.castShadow = true;
        anomalyGroup.add(rightLeg);

        anomalyGroup.position.set(-4, 0.05, -8);
        anomalyGroup.scale.set(1, 1.3, 1);
        scene.add(anomalyGroup);

        const anomalyState = {
            group: anomalyGroup,
            position: new THREE.Vector3(-4, 0.05, -8),
            velocity: new THREE.Vector3(),
            patrolTarget: new THREE.Vector3(-4, 0.05, -8),
            state: 'patrol', // 'patrol', 'chase', 'stunned'
            stunTimer: 0,
            chaseTimer: 0,
            patrolTimer: 0,
            speed: 1.2,
            chaseSpeed: 2.8,
            patrolSpeed: 0.8,
            detectionRange: 18,
            crouchDetectionRange: 7,
            loseInterestTime: 12,
            floorLevel: 0,
            twitchTimer: 0,
            twitchAmount: 0,
        };

        function setAnomalyFloor(floor) {
            anomalyState.floorLevel = floor;
            anomalyState.position.y = floor * FLOOR_HEIGHT + 0.05;
            anomalyGroup.position.copy(anomalyState.position);
        }

        function getRandomPatrolTarget(floor) {
            const y = floor * FLOOR_HEIGHT + 0.05;
            const halfW = BUILDING_WIDTH / 2 - 1;
            const halfL = BUILDING_LENGTH / 2 - 1;
            return new THREE.Vector3(
                (Math.random() - 0.5) * halfW * 2,
                y,
                (Math.random() - 0.5) * halfL * 2
            );
        }

        setAnomalyFloor(0);
        anomalyState.patrolTarget.copy(getRandomPatrolTarget(0));

        // ==================== PLAYER STATE ====================
        const playerState = {
            position: new THREE.Vector3(2, 1.6, -BUILDING_LENGTH / 2 + 3),
            velocity: new THREE.Vector3(),
            yaw: 0,
            pitch: -0.05,
            isCrouching: false,
            targetCrouch: false,
            crouchAmount: 0,
            moveForward: 0,
            moveRight: 0,
            walkSpeed: 2.5,
            crouchSpeed: 1.0,
            currentFloor: 0,
            isOnStairs: false,
            stairProgress: 0,
            activeStairZone: null,
            flashlightOn: true,
            flashlightStunCooldown: 0,
            isGameOver: false,
            hasWon: false,
            anomalyNearby: false,
        };

        // ==================== FLASHLIGHT ====================
        const flashlightSpot = new THREE.SpotLight(0xfffbe8, 30, 18, Math.PI / 10, 0.3, 1);
        flashlightSpot.position.set(0, 0, 0);
        flashlightSpot.castShadow = true;
        flashlightSpot.shadow.mapSize.width = 512;
        flashlightSpot.shadow.mapSize.height = 512;
        flashlightSpot.shadow.camera.near = 0.2;
        flashlightSpot.shadow.camera.far = 25;
        const flashlightTarget = new THREE.Object3D();
        flashlightTarget.position.set(0, 0, -10);
        scene.add(flashlightTarget);
        flashlightSpot.target = flashlightTarget;
        camera.add(flashlightSpot);
        camera.add(flashlightTarget);
        scene.add(camera);

        // ==================== COLLISION DETECTION ====================
        function checkWallCollision(x, y, z, radius = 0.3) {
            for (const wall of wallColliders) {
                if (
                    x + radius > wall.minX && x - radius < wall.maxX &&
                    y + 0.1 > wall.minY && y - 1.6 < wall.maxY &&
                    z + radius > wall.minZ && z - radius < wall.maxZ
                ) {
                    return true;
                }
            }
            return false;
        }

        function resolveWallCollision(x, y, z, radius = 0.3) {
            const result = { x, y, z, collided: false };
            for (const wall of wallColliders) {
                if (
                    x + radius > wall.minX && x - radius < wall.maxX &&
                    y + 0.1 > wall.minY && y - 1.6 < wall.maxY &&
                    z + radius > wall.minZ && z - radius < wall.maxZ
                ) {
                    result.collided = true;
                    // Push out
                    const overlapX = Math.min(x + radius - wall.minX, wall.maxX - (x - radius));
                    const overlapZ = Math.min(z + radius - wall.minZ, wall.maxZ - (z - radius));
                    if (overlapX < overlapZ) {
                        if (x > (wall.minX + wall.maxX) / 2) {
                            result.x = wall.maxX + radius;
                        } else {
                            result.x = wall.minX - radius;
                        }
                    } else {
                        if (z > (wall.minZ + wall.maxZ) / 2) {
                            result.z = wall.maxZ + radius;
                        } else {
                            result.z = wall.minZ - radius;
                        }
                    }
                }
            }
            return result;
        }

        function getFloorY(x, z) {
            // Check stair zones first
            for (const sz of stairZones) {
                if (
                    Math.abs(x - sz.x) < sz.width / 2 + 0.5 &&
                    z >= sz.zStart - 0.3 && z <= sz.zEnd + 0.3
                ) {
                    const progress = (z - sz.zStart) / (sz.zEnd - sz.zStart);
                    const clampedProgress = Math.max(0, Math.min(1, progress));
                    return sz.yStart + clampedProgress * (sz.yEnd - sz.yStart);
                }
            }
            // Check floor surfaces
            for (const fs of floorSurfaces) {
                if (x >= fs.minX && x <= fs.maxX && z >= fs.minZ && z <= fs.maxZ) {
                    return fs.y;
                }
            }
            return 0;
        }

        function getPlayerFloor(x, z) {
            const fy = getFloorY(x, z);
            return Math.round(fy / FLOOR_HEIGHT);
        }

        // ==================== INPUT HANDLING ====================
        const keys = {};
        let isPointerLocked = false;

        document.addEventListener('keydown', (e) => {
            keys[e.key.toLowerCase()] = true;
            if (e.key.toLowerCase() === 'c') {
                playerState.targetCrouch = !playerState.targetCrouch;
            }
            initAudio();
        });
        document.addEventListener('keyup', (e) => {
            keys[e.key.toLowerCase()] = false;
        });

        canvas.addEventListener('click', () => {
            canvas.requestPointerLock();
            initAudio();
        });
        document.addEventListener('pointerlockchange', () => {
            isPointerLocked = document.pointerLockElement === canvas;
        });
        document.addEventListener('mousemove', (e) => {
            if (isPointerLocked && !playerState.isGameOver && !playerState.hasWon) {
                playerState.yaw -= e.movementX * 0.002;
                playerState.pitch -= e.movementY * 0.002;
                playerState.pitch = Math.max(-1.2, Math.min(0.5, playerState.pitch));
            }
        });

        // Touch look
        let touchLookActive = false;
        let lastTouchLook = { x: 0, y: 0 };
        lookArea.addEventListener('pointerdown', (e) => {
            touchLookActive = true;
            lastTouchLook = { x: e.clientX, y: e.clientY };
            lookArea.setPointerCapture(e.pointerId);
            initAudio();
        });
        lookArea.addEventListener('pointermove', (e) => {
            if (touchLookActive && !playerState.isGameOver && !playerState.hasWon) {
                const dx = e.clientX - lastTouchLook.x;
                const dy = e.clientY - lastTouchLook.y;
                playerState.yaw -= dx * 0.004;
                playerState.pitch -= dy * 0.004;
                playerState.pitch = Math.max(-1.2, Math.min(0.5, playerState.pitch));
                lastTouchLook = { x: e.clientX, y: e.clientY };
            }
        });
        lookArea.addEventListener('pointerup', () => { touchLookActive = false; });
        lookArea.addEventListener('pointerleave', () => { touchLookActive = false; });

        // D-pad buttons
        function setupDPadButton(id, action, value) {
            const btn = document.getElementById(id);
            let intervalId = null;
            btn.addEventListener('pointerdown', (e) => {
                e.preventDefault();
                initAudio();
                action(value);
                intervalId = setInterval(() => action(value), 50);
            });
            btn.addEventListener('pointerup', (e) => {
                e.preventDefault();
                if (intervalId) clearInterval(intervalId);
                intervalId = null;
                action(0);
            });
            btn.addEventListener('pointerleave', () => {
                if (intervalId) clearInterval(intervalId);
                intervalId = null;
                action(0);
            });
        }
        setupDPadButton('btn-up', (v) => { playerState.moveForward = v; }, 1);
        setupDPadButton('btn-down', (v) => { playerState.moveForward = v; }, -1);
        setupDPadButton('btn-left', (v) => { playerState.moveRight = v; }, 1);
        setupDPadButton('btn-right', (v) => { playerState.moveRight = v; }, -1);

        btnCrouch.addEventListener('pointerdown', (e) => {
            e.preventDefault();
            initAudio();
            playerState.targetCrouch = !playerState.targetCrouch;
        });

        // ==================== GAME LOOP ====================
        const clock = new THREE.Clock();
        let lastFrameTime = performance.now();

        function updatePlayer(deltaTime) {
            if (playerState.isGameOver || playerState.hasWon) return;

            // Keyboard input
            if (keys['w'] || keys['arrowup']) playerState.moveForward = 1;
            if (keys['s'] || keys['arrowdown']) playerState.moveForward = -1;
            if (keys['a'] || keys['arrowleft']) playerState.moveRight = 1;
            if (keys['d'] || keys['arrowright']) playerState.moveRight = -1;
            if (!keys['w'] && !keys['arrowup'] && !keys['s'] && !keys['arrowdown']) {
                if (!document.pointerLockElement && !touchLookActive) {
                    // If no keyboard and no dpad active, check dpad state
                }
            }
            if (!keys['a'] && !keys['arrowleft'] && !keys['d'] && !keys['arrowright']) {
                // same
            }

            // Smooth crouch
            const crouchSpeed = 8;
            if (playerState.targetCrouch) {
                playerState.crouchAmount = Math.min(1, playerState.crouchAmount + crouchSpeed * deltaTime);
            } else {
                playerState.crouchAmount = Math.max(0, playerState.crouchAmount - crouchSpeed * deltaTime);
            }
            playerState.isCrouching = playerState.crouchAmount > 0.6;

            const speed = playerState.isCrouching ? playerState.crouchSpeed : playerState.walkSpeed;
            const forward = new THREE.Vector3(-Math.sin(playerState.yaw), 0, -Math.cos(playerState.yaw)).normalize();
            const right = new THREE.Vector3(Math.cos(playerState.yaw), 0, -Math.sin(playerState.yaw)).normalize();

            const moveDir = new THREE.Vector3();
            moveDir.addScaledVector(forward, playerState.moveForward);
            moveDir.addScaledVector(right, playerState.moveRight);
            if (moveDir.length() > 1) moveDir.normalize();

            const newX = playerState.position.x + moveDir.x * speed * deltaTime;
            const newZ = playerState.position.z + moveDir.z * speed * deltaTime;

            // Check collision
            const radius = 0.35;
            const resolved = resolveWallCollision(newX, playerState.position.y, newZ, radius);

            // Update position
            playerState.position.x = resolved.x;
            playerState.position.z = resolved.z;

            // Get floor Y
            const floorY = getFloorY(playerState.position.x, playerState.position.z);
            const targetY = floorY + 1.6 - playerState.crouchAmount * 0.55;
            playerState.position.y += (targetY - playerState.position.y) * Math.min(1, 12 * deltaTime);

            // Determine current floor
            playerState.currentFloor = Math.round(floorY / FLOOR_HEIGHT);
            playerState.currentFloor = Math.max(0, Math.min(2, playerState.currentFloor));

            // Check if on stairs
            playerState.isOnStairs = false;
            playerState.activeStairZone = null;
            for (const sz of stairZones) {
                if (
                    Math.abs(playerState.position.x - sz.x) < sz.width / 2 + 0.5 &&
                    playerState.position.z >= sz.zStart - 0.3 &&
                    playerState.position.z <= sz.zEnd + 0.3
                ) {
                    playerState.isOnStairs = true;
                    playerState.activeStairZone = sz;
                    break;
                }
            }

            // Reset movement flags (for keyboard, they'll be set again next frame if keys held)
            if (!keys['w'] && !keys['arrowup'] && playerState.moveForward === 1 &&
                document.activeElement === document.body) {
                // Check if dpad is still being pressed
            }
            // We'll reset at end of frame
        }

        function updateAnomaly(deltaTime) {
            if (playerState.isGameOver || playerState.hasWon) return;

            const aState = anomalyState;
            const pPos = playerState.position;
            const aPos = aState.position;
            const distToPlayer = aPos.distanceTo(pPos);
            const playerFloor = playerState.currentFloor;
            const anomalyFloor = aState.floorLevel;

            // Determine if anomaly can see player
            let canSeePlayer = false;
            const effectiveDetectionRange = playerState.isCrouching ?
                aState.crouchDetectionRange :
                aState.detectionRange;

            if (distToPlayer < effectiveDetectionRange && Math.abs(anomalyFloor - playerFloor) <= 1) {
                // Raycast check (simplified - check if same general area)
                const dirToPlayer = new THREE.Vector3().subVectors(pPos, aPos).normalize();
                const dotProduct = dirToPlayer.dot(new THREE.Vector3(0, 0, -1)); // rough facing check
                canSeePlayer = true; // In liminal space, the anomaly senses you
                // But check if player is on different floor without stairs nearby
                if (anomalyFloor !== playerFloor && !playerState.isOnStairs) {
                    canSeePlayer = distToPlayer < 5; // Reduced range across floors
                }
            }

            // State machine
            if (aState.state === 'stunned') {
                aState.stunTimer -= deltaTime;
                if (aState.stunTimer <= 0) {
                    aState.state = 'patrol';
                    aState.patrolTarget.copy(getRandomPatrolTarget(aState.floorLevel));
                }
                // Slow drift backward
                const backDir = new THREE.Vector3().subVectors(aPos, pPos).normalize();
                if (backDir.length() < 0.1) backDir.set(0, 0, 1);
                aState.velocity.copy(backDir.multiplyScalar(1.5));
            } else if (aState.state === 'chase') {
                aState.chaseTimer -= deltaTime;
                if (!canSeePlayer && aState.chaseTimer <= 0) {
                    aState.state = 'patrol';
                    aState.patrolTarget.copy(getRandomPatrolTarget(aState.floorLevel));
                } else if (canSeePlayer) {
                    aState.chaseTimer = aState.loseInterestTime;
                    const dirToPlayer = new THREE.Vector3().subVectors(pPos, aPos).normalize();
                    // If player is on different floor, move toward stairs
                    if (anomalyFloor !== playerFloor) {
                        // Find nearest stair zone to move toward player's floor
                        const targetStair = stairZones.find(sz =>
                            (sz.floorFrom === anomalyFloor && sz.floorTo === playerFloor) ||
                            (sz.floorTo === anomalyFloor && sz.floorFrom === playerFloor)
                        );
                        if (targetStair) {
                            const stairMidZ = (targetStair.zStart + targetStair.zEnd) / 2;
                            const toStair = new THREE.Vector3(targetStair.x, aPos.y, stairMidZ).sub(aPos).normalize();
                            aState.velocity.copy(toStair.multiplyScalar(aState.chaseSpeed));
                        } else {
                            aState.velocity.copy(dirToPlayer.multiplyScalar(aState.chaseSpeed));
                        }
                    } else {
                        aState.velocity.copy(dirToPlayer.multiplyScalar(aState.chaseSpeed));
                    }
                }
            } else { // patrol
                aState.patrolTimer -= deltaTime;
                const distToTarget = aPos.distanceTo(aState.patrolTarget);
                if (distToTarget < 1.5 || aState.patrolTimer <= 0) {
                    aState.patrolTarget.copy(getRandomPatrolTarget(aState.floorLevel));
                    aState.patrolTimer = 4 + Math.random() * 8;
                }
                const dirToTarget = new THREE.Vector3().subVectors(aState.patrolTarget, aPos).normalize();
                aState.velocity.copy(dirToTarget.multiplyScalar(aState.patrolSpeed));

                if (canSeePlayer) {
                    aState.state = 'chase';
                    aState.chaseTimer = aState.loseInterestTime;
                }
            }

            // Move anomaly
            const newAPos = aState.position.clone().add(
                new THREE.Vector3().copy(aState.velocity).multiplyScalar(deltaTime)
            );
            // Clamp to building
            const halfW = BUILDING_WIDTH / 2 - 1;
            const halfL = BUILDING_LENGTH / 2 - 1;
            newAPos.x = Math.max(-halfW, Math.min(halfW, newAPos.x));
            newAPos.z = Math.max(-halfL, Math.min(halfL, newAPos.z));
            // Get floor Y for anomaly
            const aFloorY = getFloorY(newAPos.x, newAPos.z);
            newAPos.y = aFloorY + 0.05;
            aState.floorLevel = Math.round(aFloorY / FLOOR_HEIGHT);
            aState.floorLevel = Math.max(0, Math.min(2, aState.floorLevel));

            // Simple wall collision for anomaly
            const aResolved = resolveWallCollision(newAPos.x, newAPos.y, newAPos.z, 0.4);
            aState.position.copy(new THREE.Vector3(aResolved.x, aResolved.y, aResolved.z));
            anomalyGroup.position.copy(aState.position);

            // Twitch animation
            aState.twitchTimer -= deltaTime;
            if (aState.twitchTimer <= 0) {
                aState.twitchTimer = 0.3 + Math.random() * 2;
                aState.twitchAmount = Math.random() * 0.15;
            }
            const twitch = aState.twitchAmount * Math.sin(performance.now() * 0.03);
            anomalyGroup.rotation.z = twitch;
            anomalyGroup.rotation.x = twitch * 0.5;

            // Anomaly looks toward player when chasing
            if (aState.state === 'chase') {
                anomalyGroup.lookAt(new THREE.Vector3(pPos.x, aState.position.y + 1.5, pPos.z));
            } else if (aState.state === 'patrol') {
                const lookTarget = aState.patrolTarget.clone();
                lookTarget.y = aState.position.y + 1.5;
                anomalyGroup.lookAt(lookTarget);
            }

            // Check if anomaly caught player
            if (distToPlayer < 1.2 && aState.state === 'chase' && !playerState.isGameOver && !playerState.hasWon) {
                triggerGameOver();
            }

            // Heartbeat
            if (distToPlayer < 15 && aState.state === 'chase') {
                setHeartbeat((15 - distToPlayer) / 15 * 0.3);
                playerState.anomalyNearby = true;
            } else if (distToPlayer < 10) {
                setHeartbeat(0.05);
                playerState.anomalyNearby = true;
            } else {
                setHeartbeat(0);
                playerState.anomalyNearby = false;
            }
        }

        function updateFlashlight(deltaTime) {
            if (playerState.flashlightStunCooldown > 0) {
                playerState.flashlightStunCooldown -= deltaTime;
            }

            // Update flashlight position (attached to camera)
            flashlightSpot.intensity = playerState.flashlightOn ? 30 : 0;
            flashlightSpot.position.copy(camera.position);
            const flashDir = new THREE.Vector3(0, 0, -1).applyQuaternion(camera.quaternion);
            flashlightTarget.position.copy(camera.position).add(flashDir.multiplyScalar(10));

            // Check if flashlight hits anomaly
            if (playerState.flashlightOn && playerState.flashlightStunCooldown <= 0 && anomalyState.state !== 'stunned') {
                const aPos = anomalyState.position;
                const camPos = camera.position;
                const toAnomaly = new THREE.Vector3().subVectors(aPos, camPos);
                const distToAnomaly = toAnomaly.length();
                const dirToAnomaly = toAnomaly.normalize();
                const camForward = new THREE.Vector3(0, 0, -1).applyQuaternion(camera.quaternion).normalize();
                const dotProduct = dirToAnomaly.dot(camForward);
                const flashlightConeAngle = Math.cos(Math.PI / 9); // ~20 degree half-cone

                if (dotProduct > flashlightConeAngle && distToAnomaly < 14) {
                    // Hit! Push anomaly back
                    const pushDir = new THREE.Vector3().subVectors(aPos, camPos).normalize();
                    pushDir.y = 0;
                    pushDir.normalize();
                    const pushDistance = 5;
                    const newPos = aPos.clone().add(pushDir.multiplyScalar(pushDistance));
                    const halfW = BUILDING_WIDTH / 2 - 1;
                    const halfL = BUILDING_LENGTH / 2 - 1;
                    newPos.x = Math.max(-halfW, Math.min(halfW, newPos.x));
                    newPos.z = Math.max(-halfL, Math.min(halfL, newPos.z));
                    newPos.y = getFloorY(newPos.x, newPos.z) + 0.05;
                    anomalyState.position.copy(newPos);
                    anomalyGroup.position.copy(newPos);
                    anomalyState.state = 'stunned';
                    anomalyState.stunTimer = 2.5;
                    anomalyState.velocity.set(0, 0, 0);
                    playerState.flashlightStunCooldown = 1.0;
                    // Glitch effect
                    gameContainer.classList.add('glitch-active');
                    setTimeout(() => gameContainer.classList.remove('glitch-active'), 300);
                }
            }
        }

        function checkWinCondition() {
            if (playerState.hasWon || playerState.isGameOver) return;
            if (playerState.currentFloor === 2) {
                const dx = playerState.position.x - exitDoorX;
                const dz = playerState.position.z - exitDoorZ;
                const distToExit = Math.sqrt(dx * dx + dz * dz);
                if (distToExit < 2.0) {
                    triggerVictory();
                }
            }
        }

        function triggerGameOver() {
            playerState.isGameOver = true;
            setHeartbeat(0);
            messageTitle.textContent = 'KAU TERTANGKAP';
            messageTitle.style.color = '#ff3333';
            messageSubtitle.textContent = 'Anomali itu menemukanmu...';
            messageOverlay.classList.add('show');
            document.exitPointerLock();
        }

        function triggerVictory() {
            playerState.hasWon = true;
            setHeartbeat(0);
            messageTitle.textContent = 'KAU BERHASIL!';
            messageTitle.style.color = '#ffdd66';
            messageSubtitle.textContent = 'Pintu bercahaya membawamu keluar dari Matsadarooms.';
            messageOverlay.classList.add('show');
            document.exitPointerLock();
            // Bright flash
            renderer.toneMappingExposure = 5;
            setTimeout(() => { renderer.toneMappingExposure = 0.7; }, 200);
        }

        function resetGame() {
            playerState.position.set(2, 1.6, -BUILDING_LENGTH / 2 + 3);
            playerState.velocity.set(0, 0, 0);
            playerState.yaw = 0;
            playerState.pitch = -0.05;
            playerState.isCrouching = false;
            playerState.targetCrouch = false;
            playerState.crouchAmount = 0;
            playerState.moveForward = 0;
            playerState.moveRight = 0;
            playerState.currentFloor = 0;
            playerState.isOnStairs = false;
            playerState.flashlightOn = true;
            playerState.flashlightStunCooldown = 0;
            playerState.isGameOver = false;
            playerState.hasWon = false;
            playerState.anomalyNearby = false;
            setAnomalyFloor(0);
            anomalyState.position.set(-4, 0.05, -8);
            anomalyState.velocity.set(0, 0, 0);
            anomalyState.state = 'patrol';
            anomalyState.stunTimer = 0;
            anomalyState.chaseTimer = 0;
            anomalyState.patrolTimer = 3;
            anomalyState.patrolTarget.copy(getRandomPatrolTarget(0));
            anomalyGroup.position.copy(anomalyState.position);
            anomalyGroup.rotation.set(0, 0, 0);
            setHeartbeat(0);
            messageOverlay.classList.remove('show');
            renderer.toneMappingExposure = 0.7;
            camera.position.copy(new THREE.Vector3(playerState.position.x, playerState.position.y, playerState.position.z));
            camera.rotation.set(playerState.pitch, playerState.yaw, 0);
        }

        btnRestart.addEventListener('click', (e) => {
            e.stopPropagation();
            resetGame();
            initAudio();
        });

        // ==================== RENDER LOOP ====================
        function animate(timestamp) {
            requestAnimationFrame(animate);

            const deltaTime = Math.min(0.15, (timestamp - lastFrameTime) / 1000);
            lastFrameTime = timestamp;

            if (!playerState.isGameOver && !playerState.hasWon) {
                updatePlayer(deltaTime);
                updateAnomaly(deltaTime);
                updateFlashlight(deltaTime);
                checkWinCondition();
            }

            // Update camera
            camera.position.set(playerState.position.x, playerState.position.y, playerState.position.z);
            camera.rotation.set(playerState.pitch, playerState.yaw, 0);

            // Update flashlight position in camera space
            flashlightSpot.position.set(0, 0, 0);
            flashlightTarget.position.set(0, 0, -10);

            // Floor indicator
            const floorNames = ['LANTAI 1 (Dasar)', 'LANTAI 2', 'LANTAI 3 (Atas)'];
            floorIndicator.textContent = floorNames[playerState.currentFloor] || 'LANTAI ?';

            // Crouch button visual
            if (playerState.isCrouching) {
                btnCrouch.classList.add('active');
            } else {
                btnCrouch.classList.remove('active');
            }

            // Flicker lights
            const time = timestamp * 0.001;
            for (const group of flickerGroups) {
                const flicker = group.userData;
                const noise = Math.sin(time * 7.3 + flicker.flickerOffset) * 0.5 +
                    Math.sin(time * 13.7 + flicker.flickerOffset * 1.7) * 0.3 +
                    Math.sin(time * 23.1 + flicker.flickerOffset * 2.9) * 0.2;
                const flickerVal = 1 + noise * 0.4;
                flicker.pointLight.intensity = flicker.baseIntensity * Math.max(0.3, flickerVal);
            }

            // Animate exit door glow
            const glowPulse = 1 + Math.sin(timestamp * 0.003) * 0.3 + Math.sin(timestamp * 0.007) * 0.2;
            exitPointLight.intensity = 20 * glowPulse;
            exitGlow.material.opacity = 0.75 + Math.sin(timestamp * 0.005) * 0.25;
            exitParticles.rotation.y += deltaTime * 0.3;
            exitParticles.rotation.x += deltaTime * 0.15;

            // VHS glitch effect - occasional
            if (Math.random() < 0.003 && !playerState.isGameOver && !playerState.hasWon) {
                vhsOverlay.style.opacity = '0.7';
                setTimeout(() => { vhsOverlay.style.opacity = '1'; }, 60);
            }

            // Reset movement flags (for keyboard where keys might not be held)
            const anyDPadActive = document.pointerLockElement === null &&
                (playerState.moveForward !== 0 || playerState.moveRight !== 0);
            if (!anyDPadActive && !isPointerLocked && !touchLookActive) {
                // Check if keyboard keys are actually down
                const keyActive = keys['w'] || keys['arrowup'] || keys['s'] || keys['arrowdown'] ||
                    keys['a'] || keys['arrowleft'] || keys['d'] || keys['arrowright'];
                if (!keyActive && !touchLookActive) {
                    playerState.moveForward = 0;
                    playerState.moveRight = 0;
                }
            }
            // Actually, let's reset keyboard-based movement each frame and re-apply from keys
            const kbForward = (keys['w'] || keys['arrowup']) ? 1 : (keys['s'] || keys['arrowdown']) ? -1 : 0;
            const kbRight = (keys['d'] || keys['arrowright']) ? 1 : (keys['a'] || keys['arrowleft']) ? -1 : 0;
            if (kbForward !== 0) playerState.moveForward = kbForward;
            if (kbRight !== 0) playerState.moveRight = kbRight;
            if (kbForward === 0 && kbRight === 0 && !anyDPadActive && !touchLookActive &&
                !keys['w'] && !keys['arrowup'] && !keys['s'] && !keys['arrowdown'] &&
                !keys['a'] && !keys['arrowleft'] && !keys['d'] && !keys['arrowright']) {
                // Only reset if no dpad is active
                if (document.pointerLockElement || (!document.pointerLockElement && playerState.moveForward === 0 &&
                        playerState.moveRight === 0)) {
                    // keep as is
                }
            }

            renderer.render(scene, camera);
        }

        // ==================== INITIALIZATION ====================
        function init() {
            camera.position.set(playerState.position.x, playerState.position.y, playerState.position.z);
            camera.rotation.set(playerState.pitch, playerState.yaw, 0);
            flashlightSpot.position.set(0, 0, 0);
            flashlightTarget.position.set(0, 0, -10);
            lastFrameTime = performance.now();
            requestAnimationFrame(animate);
        }

        window.addEventListener('resize', () => {
            camera.aspect = window.innerWidth / window.innerHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(window.innerWidth, window.innerHeight);
        });

        // Prevent zoom on mobile
        document.addEventListener('gesturestart', (e) => e.preventDefault());
        document.addEventListener('gesturechange', (e) => e.preventDefault());
        document.addEventListener('gestureend', (e) => e.preventDefault());

        // Start the game
        init();
        console.log('🔦 MATSADAROOMS - Selamat datang di Madrasah Tsanawiyah yang terlantar...');
        console.log('🎯 Tujuan: Temukan pintu bercahaya di Lantai 3!');
        console.log('🕹️  Kontrol: WASD/Panah = Jalan | Mouse = Lihat | C = Jongkok | Senter otomatis menyala');
        console.log('📱 Mobile: D-Pad kiri = Jalan | Area kanan = Lihat | Tombol kanan = Jongkok');
        console.log('⚠️  Hati-hati dengan Anomali Hitam yang berkeliaran...');
    </script>
</body>
</html>
