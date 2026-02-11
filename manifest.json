<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>VR Grid Explorer</title>
    <!-- PWA Link for Quest Library Installation -->
    <link rel="manifest" href="manifest.json">
    <script>
      if ('serviceWorker' in navigator) {
        navigator.serviceWorker.register('./sw.js');
      }
    </script>
    <style>
        body { margin: 0; background-color: #ffffff; overflow: hidden; font-family: sans-serif; }
        #overlay { position: absolute; top: 20px; left: 20px; color: #333; background: rgba(255, 255, 255, 0.8); padding: 15px; border-radius: 8px; pointer-events: none; z-index: 10; border: 1px solid #ccc; }
        #vr-button { position: absolute; bottom: 20px; left: 50%; transform: translateX(-50%); padding: 12px 24px; border: 1px solid #333; border-radius: 4px; background: #fff; color: #333; cursor: pointer; z-index: 100; font-weight: bold; }
    </style>
</head>
<body>
    <div id="overlay">
        <h2>VR Grid Explorer</h2>
        <p>VR: Left Stick to Move | Triggers to Grab & Toss</p>
        <p><strong>A:</strong> Sunset | <strong>B:</strong> White | <strong>X:</strong> Synthwave</p>
    </div>

    <!-- Core Three.js Engine -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>

    <script>
        let camera, scene, renderer, cameraRig;
        let controller1, controller2, controllerGrip1, controllerGrip2;
        let ambientLight, sunLight, gridHelper;
        
        const interactables = [];
        const movingObjects = [];
        const heldObjects = { left: null, right: null };
        const moveDirection = new THREE.Vector3();
        
        // Physics constants
        const gravity = -0.005;
        const friction = 0.98;
        
        // Track controller positions for velocity calculation (Tossing)
        const controllerPositions = {
            left: { current: new THREE.Vector3(), previous: new THREE.Vector3(), velocity: new THREE.Vector3() },
            right: { current: new THREE.Vector3(), previous: new THREE.Vector3(), velocity: new THREE.Vector3() }
        };

        const GRAB_RADIUS = 0.6; 
        const buttonStates = { aPressed: false, bPressed: false, xPressed: false };

        function createVRButton(renderer) {
            const button = document.createElement('button');
            button.id = 'vr-button';
            button.textContent = 'ENTER VR';
            if ('xr' in navigator) {
                navigator.xr.isSessionSupported('immersive-vr').then((supported) => {
                    if (supported) {
                        button.onclick = () => {
                            if (renderer.xr.isPresenting) return;
                            navigator.xr.requestSession('immersive-vr', { optionalFeatures: ['local-floor', 'bounded-floor'] }).then((session) => {
                                renderer.xr.setSession(session);
                                button.textContent = 'EXIT VR';
                                session.addEventListener('end', () => { button.textContent = 'ENTER VR'; });
                            });
                        };
                    } else { button.textContent = 'VR NOT SUPPORTED'; }
                });
            } else { button.textContent = 'WEBXR NOT FOUND'; }
            return button;
        }

        init();
        animate();

        function init() {
            scene = new THREE.Scene();
            scene.background = new THREE.Color(0xf0f0f0);
            scene.fog = new THREE.Fog(0xf0f0f0, 10, 80);

            camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 2000);
            cameraRig = new THREE.Group();
            cameraRig.position.set(0, 0, 3);
            cameraRig.add(camera);
            scene.add(cameraRig);

            renderer = new THREE.WebGLRenderer({ antialias: true });
            renderer.setPixelRatio(window.devicePixelRatio);
            renderer.setSize(window.innerWidth, window.innerHeight);
            renderer.xr.enabled = true;
            document.body.appendChild(renderer.domElement);
            document.body.appendChild(createVRButton(renderer));

            // Default Lighting
            ambientLight = new THREE.AmbientLight(0xffffff, 0.8);
            scene.add(ambientLight);
            sunLight = new THREE.DirectionalLight(0xffffff, 0.6);
            sunLight.position.set(5, 10, 5);
            scene.add(sunLight);

            // Grid
            gridHelper = new THREE.GridHelper(500, 250, 0xcccccc, 0xdddddd);
            scene.add(gridHelper);

            // Populate Blocks
            const geometry = new THREE.BoxGeometry(0.2, 0.2, 0.2);
            for (let i = 0; i < 60; i++) { 
                const material = new THREE.MeshStandardMaterial({ color: new THREE.Color().setHSL(Math.random(), 0.8, 0.6), roughness: 0.2 });
                const cube = new THREE.Mesh(geometry, material);
                cube.position.set((Math.random() - 0.5) * 30, 0.1, (Math.random() - 0.5) * 30);
                cube.userData.velocity = new THREE.Vector3(0, 0, 0);
                scene.add(cube);
                interactables.push(cube);
            }

            // Setup Controllers
            controller1 = renderer.xr.getController(0);
            controller1.addEventListener('selectstart', () => onTriggerDown('left'));
            controller1.addEventListener('selectend', () => onTriggerUp('left'));
            cameraRig.add(controller1);

            controller2 = renderer.xr.getController(1);
            controller2.addEventListener('selectstart', () => onTriggerDown('right'));
            controller2.addEventListener('selectend', () => onTriggerUp('right'));
            cameraRig.add(controller2);

            const controllerGeo = new THREE.BoxGeometry(0.04, 0.04, 0.12);
            const controllerMat = new THREE.MeshStandardMaterial({ color: 0x333333 });
            controllerGrip1 = renderer.xr.getControllerGrip(0);
            controllerGrip1.add(new THREE.Mesh(controllerGeo, controllerMat));
            cameraRig.add(controllerGrip1);

            controllerGrip2 = renderer.xr.getControllerGrip(1);
            controllerGrip2.add(new THREE.Mesh(controllerGeo, controllerMat));
            cameraRig.add(controllerGrip2);

            window.addEventListener('resize', () => {
                camera.aspect = window.innerWidth / window.innerHeight;
                camera.updateProjectionMatrix();
                renderer.setSize(window.innerWidth, window.innerHeight);
            });
        }

        // Environment Control Functions
        function setSunsetMode() {
            scene.background = new THREE.Color(0xff7e5f);
            scene.fog.color = new THREE.Color(0xfeb47b);
            scene.fog.near = 5; scene.fog.far = 60;
            ambientLight.color.setHex(0xffaa88); ambientLight.intensity = 0.5;
            sunLight.color.setHex(0xff6600); sunLight.intensity = 1.5;
            sunLight.position.set(-10, 2, -10);
            scene.remove(gridHelper);
            gridHelper = new THREE.GridHelper(500, 250, 0xff3300, 0x221100);
            scene.add(gridHelper);
        }

        function setSynthwaveMode() {
            scene.background = new THREE.Color(0x050510); 
            scene.fog.color = new THREE.Color(0x220033);
            scene.fog.near = 2; scene.fog.far = 40;
            ambientLight.color.setHex(0x3300ff); ambientLight.intensity = 0.4;
            sunLight.color.setHex(0xff00ff); sunLight.intensity = 2.0;
            sunLight.position.set(0, 5, -20);
            scene.remove(gridHelper);
            gridHelper = new THREE.GridHelper(500, 250, 0xff00ff, 0x110022);
            scene.add(gridHelper);
        }

        function setDefaultMode() {
            const white = new THREE.Color(0xf0f0f0);
            scene.background = white; scene.fog.color = white;
            scene.fog.near = 10; scene.fog.far = 80;
            ambientLight.color.setHex(0xffffff); ambientLight.intensity = 0.8;
            sunLight.color.setHex(0xffffff); sunLight.intensity = 0.6;
            sunLight.position.set(5, 10, 5);
            scene.remove(gridHelper);
            gridHelper = new THREE.GridHelper(500, 250, 0xcccccc, 0xdddddd);
            scene.add(gridHelper);
        }

        function onTriggerDown(hand) {
            const grip = hand === 'left' ? controllerGrip1 : controllerGrip2;
            const controller = hand === 'left' ? controller1 : controller2;
            let closestObj = null; let minDist = GRAB_RADIUS;
            const worldPos = new THREE.Vector3(); grip.getWorldPosition(worldPos);
            interactables.forEach(obj => {
                const dist = worldPos.distanceTo(obj.position);
                if (dist < minDist) { minDist = dist; closestObj = obj; }
            });
            if (closestObj) {
                closestObj.material.emissive.setHex(0x666666);
                closestObj.userData.velocity.set(0, 0, 0);
                controller.attach(closestObj);
                heldObjects[hand] = closestObj;
                const moveIdx = movingObjects.indexOf(closestObj);
                if (moveIdx > -1) movingObjects.splice(moveIdx, 1);
            }
        }

        function onTriggerUp(hand) {
            const object = heldObjects[hand];
            if (object) {
                object.material.emissive.setHex(0x000000);
                scene.attach(object);
                const tossVelocity = controllerPositions[hand].velocity.clone();
                object.userData.velocity.copy(tossVelocity.multiplyScalar(1.5));
                heldObjects[hand] = null;
                movingObjects.push(object);
            }
        }

        function update() {
            // Track Velocity for Tossing
            const hands = { left: controllerGrip1, right: controllerGrip2 };
            for (let hand in hands) {
                const data = controllerPositions[hand];
                data.previous.copy(data.current);
                hands[hand].getWorldPosition(data.current);
                data.velocity.subVectors(data.current, data.previous);
            }

            // Input Handling (Buttons A, B, X)
            const session = renderer.xr.getSession();
            if (session) {
                for (const source of session.inputSources) {
                    if (source.gamepad && source.gamepad.buttons) {
                        const b = source.gamepad.buttons;
                        if (source.handedness === 'right') {
                            if (b[4].pressed && !buttonStates.aPressed) { setSunsetMode(); buttonStates.aPressed = true; }
                            else if (!b[4].pressed) buttonStates.aPressed = false;
                            if (b[5].pressed && !buttonStates.bPressed) { setDefaultMode(); buttonStates.bPressed = true; }
                            else if (!b[5].pressed) buttonStates.bPressed = false;
                        }
                        if (source.handedness === 'left') {
                            if (b[4].pressed && !buttonStates.xPressed) { setSynthwaveMode(); buttonStates.xPressed = true; }
                            else if (!b[4].pressed) buttonStates.xPressed = false;
                        }
                        // Movement
                        const axes = source.gamepad.axes;
                        if (Math.abs(axes[2]) > 0.1 || Math.abs(axes[3]) > 0.1) {
                            const headRotation = new THREE.Euler().setFromQuaternion(renderer.xr.getCamera(camera).quaternion, 'YXZ');
                            moveDirection.set(axes[2], 0, axes[3]).applyEuler(new THREE.Euler(0, headRotation.y, 0));
                            cameraRig.position.add(moveDirection.multiplyScalar(0.05));
                        }
                    }
                }
            }

            // Highlighting nearby objects
            const worldPos = new THREE.Vector3();
            interactables.forEach(obj => {
                if (heldObjects.left === obj || heldObjects.right === obj) return;
                let isNear = false;
                [controllerGrip1, controllerGrip2].forEach(grip => {
                    grip.getWorldPosition(worldPos);
                    if (worldPos.distanceTo(obj.position) < GRAB_RADIUS) isNear = true;
                });
                if (isNear) { obj.material.emissive.setHex(0x222222); obj.scale.set(1.2, 1.2, 1.2); }
                else { obj.material.emissive.setHex(0x000000); obj.scale.set(1, 1, 1); }
            });

            // Physics Loop
            for (let i = movingObjects.length - 1; i >= 0; i--) {
                const obj = movingObjects[i]; const vel = obj.userData.velocity;
                vel.y += gravity; obj.position.add(vel);
                if (obj.position.y <= 0.1) {
                    obj.position.y = 0.1;
                    if (Math.abs(vel.y) > 0.01) vel.y *= -0.4; else vel.y = 0;
                    vel.x *= friction; vel.z *= friction;
                    if (Math.abs(vel.x) < 0.001 && Math.abs(vel.z) < 0.001 && Math.abs(vel.y) < 0.001) movingObjects.splice(i, 1);
                }
            }
        }

        function animate() {
            renderer.setAnimationLoop(() => {
                update();
                renderer.render(scene, camera);
            });
        }
    </script>
</body>
</html>
