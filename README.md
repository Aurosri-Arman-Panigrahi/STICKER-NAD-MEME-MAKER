<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ultimate Meme & Sticker Maker</title>
    <!-- Load Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Load Inter Font -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;700&display=swap" rel="stylesheet">
    <!-- Removed GIF.js from here -->
    <style>
        body { font-family: 'Inter', sans-serif; }
        .meme-canvas {
            max-width: 100%;
            height: auto;
            border-radius: 0.75rem;
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.5), 0 4px 6px -2px rgba(0, 0, 0, 0.2);
            /* Important for interaction: Ensure cursor changes */
            cursor: pointer;
        }
        .scroll-container::-webkit-scrollbar {
            height: 6px;
        }
        .scroll-container::-webkit-scrollbar-thumb {
            background-color: #4b5563;
            border-radius: 3px;
        }
        .scroll-container::-webkit-scrollbar-track {
            background: #1f2937;
        }
    </style>
</head>
<body class="bg-gray-900 text-gray-100 min-h-screen p-4">

    <div class="max-w-7xl mx-auto">
        <h1 class="text-3xl font-bold mb-6 text-center text-yellow-400">🔥 Ultimate Sticker, GIF, & Meme Creator</h1>

        <div class="lg:flex lg:space-x-8">

            <!-- Controls and Templates (Sidebar) -->
            <div class="lg:w-1/3 space-y-6 mb-8 lg:mb-0">

                <!-- Template Gallery -->
                <div class="bg-gray-800 p-4 rounded-xl shadow-lg">
                    <h2 class="text-xl font-semibold mb-3">🖼️ Predefined Meme Templates</h2>
                    <div id="meme-templates" class="flex overflow-x-auto space-x-3 pb-2 scroll-container">
                        <!-- Templates will be injected here -->
                    </div>
                </div>

                <!-- Upload Section -->
                <div class="bg-gray-800 p-4 rounded-xl shadow-lg">
                    <h2 class="text-xl font-semibold mb-3">⬆️ Upload Your Image</h2>
                    <label for="image-upload" class="block w-full text-center py-3 bg-indigo-600 hover:bg-indigo-700 transition duration-200 rounded-lg cursor-pointer font-bold">
                        Choose File (PNG/JPG/GIF)
                    </label>
                    <input type="file" id="image-upload" accept="image/*" class="hidden" onchange="handleImageUpload(event)">
                </div>

                <!-- Text Editing Controls -->
                <div class="bg-gray-800 p-4 rounded-xl shadow-lg space-y-4">
                    <h2 class="text-xl font-semibold mb-3">📝 Text Editor</h2>
                    <input type="text" id="top-text" placeholder="TOP TEXT" class="w-full p-3 rounded-lg bg-gray-700 text-white placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-yellow-500" oninput="updateTextLayer('top', this.value)">
                    <input type="text" id="bottom-text" placeholder="BOTTOM TEXT" class="w-full p-3 rounded-lg bg-gray-700 text-white placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-yellow-500" oninput="updateTextLayer('bottom', this.value)">

                    <!-- Font Size & Color -->
                    <div class="flex items-center space-x-4">
                        <label for="font-size" class="text-gray-400 w-16">Size:</label>
                        <input type="range" id="font-size" min="30" max="120" value="60" class="w-full h-2 bg-gray-700 rounded-lg appearance-none cursor-pointer" oninput="updateFontSize(this.value)">
                        <span class="w-10 text-right text-sm" id="font-size-value">60px</span>
                    </div>

                    <div class="flex items-center space-x-4">
                        <label for="text-color" class="text-gray-400">Color:</label>
                        <input type="color" id="text-color" value="#FFFFFF" class="h-8 w-8 rounded-full border-none p-0 cursor-pointer" oninput="drawCanvas()">
                        <label for="outline-color" class="text-gray-400 ml-4">Outline:</label>
                        <input type="color" id="outline-color" value="#000000" class="h-8 w-8 rounded-full border-none p-0 cursor-pointer" oninput="drawCanvas()">
                    </div>
                </div>
                
                <!-- Sticker Mode Toggle -->
                <div class="bg-gray-800 p-4 rounded-xl shadow-lg flex justify-between items-center">
                    <span class="text-xl font-semibold">✨ Sticker Mode (Transparent BG)</span>
                    <label class="relative inline-flex items-center cursor-pointer">
                        <input type="checkbox" id="sticker-mode" value="" class="sr-only peer" onclick="drawCanvas()">
                        <div class="w-11 h-6 bg-gray-700 peer-focus:outline-none peer-focus:ring-4 peer-focus:ring-yellow-800 rounded-full peer peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:border-gray-300 after:border after:rounded-full after:h-5 after:w-5 after:transition-all peer-checked:bg-yellow-500"></div>
                    </label>
                </div>
            </div>

            <!-- Canvas and Download Area (Main Content) -->
            <div class="lg:w-2/3 space-y-6">
                <!-- Canvas Preview -->
                <div class="flex justify-center bg-gray-800 p-6 rounded-xl shadow-2xl">
                    <canvas id="meme-canvas" class="meme-canvas"></canvas>
                </div>

                <!-- Download Buttons -->
                <div class="bg-gray-800 p-4 rounded-xl shadow-lg">
                    <h2 class="text-xl font-semibold mb-3">⬇️ Download Options</h2>
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
                        <button onclick="downloadImage('png')" class="w-full py-3 bg-green-600 hover:bg-green-700 transition duration-200 rounded-lg font-bold">
                            Download Meme (PNG)
                        </button>
                        <button onclick="downloadImage('webp')" class="w-full py-3 bg-teal-600 hover:bg-teal-700 transition duration-200 rounded-lg font-bold">
                            Download Sticker (WebP)
                        </button>
                        <button id="gif-button" onclick="generateGif()" class="w-full py-3 bg-pink-600 hover:bg-pink-700 transition duration-200 rounded-lg font-bold disabled:bg-pink-800 disabled:cursor-not-allowed">
                            Create GIF
                        </button>
                    </div>
                    <div id="status-message" class="mt-4 text-center text-sm text-yellow-400 hidden"></div>
                </div>
            </div>
        </div>
    </div>
    
    <!-- Load GIF.js library here to ensure it's available before our script runs -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/gif.js/0.2.0/gif.min.js"></script>

    <script>
        // Global constants and variables
        const CANVAS_SIZE = 500;
        const canvas = document.getElementById('meme-canvas');
        const ctx = canvas.getContext('2d');
        let currentImage = new Image();
        let activeLayerKey = null; // Tracks 'top' or 'bottom' layer being dragged
        let lastY = 0; // Tracks the last mouse Y position

        // State object for text layers
        let textLayers = {
            top: { text: 'TOP TEXT', yPos: CANVAS_SIZE * 0.10, fontSize: 60 },
            bottom: { text: 'BOTTOM TEXT', yPos: CANVAS_SIZE * 0.90, fontSize: 60 }
        };

        // Initial Canvas Setup
        canvas.width = CANVAS_SIZE;
        canvas.height = CANVAS_SIZE;

        // Meme Templates Data
        const templates = [
            { id: 'distracted', name: 'Distracted Boyfriend', url: 'https://placehold.co/800x600/1e40af/ffffff?text=Distracted+Boyfriend' },
            { id: 'drake', name: 'Drake Hotline Bling', url: 'https://placehold.co/800x800/6b7280/ffffff?text=Drake+Hotline+Bling' },
            { id: 'cat', name: 'Woman Yelling at Cat', url: 'https://placehold.co/800x600/ef4444/ffffff?text=Woman+Yelling+at+Cat' },
            { id: 'brain', name: 'Expanding Brain', url: 'https://placehold.co/800x600/f59e0b/ffffff?text=Expanding+Brain' },
            { id: 'success', name: 'Success Kid', url: 'https://placehold.co/800x800/10b981/ffffff?text=Success+Kid' }
        ];

        document.addEventListener('DOMContentLoaded', () => {
            // Populate Templates
            const templateContainer = document.getElementById('meme-templates');
            templates.forEach(template => {
                const img = document.createElement('img');
                img.src = template.url;
                img.alt = template.name;
                img.className = 'w-24 h-24 object-cover rounded-lg cursor-pointer border-2 border-transparent hover:border-yellow-500 transition duration-150';
                img.title = template.name;
                img.onclick = () => loadTemplate(template.url);
                templateContainer.appendChild(img);
            });
            
            // Load the first template on start
            loadTemplate(templates[0].url);

            // Initial UI Sync
            document.getElementById('top-text').value = textLayers.top.text;
            document.getElementById('bottom-text').value = textLayers.bottom.text;
            document.getElementById('font-size-value').textContent = `${textLayers.top.fontSize}px`;
        });

        // --- UI Input Handlers ---

        function updateTextLayer(key, value) {
            textLayers[key].text = value.toUpperCase();
            drawCanvas();
        }

        function updateFontSize(value) {
            const size = parseInt(value);
            textLayers.top.fontSize = size;
            textLayers.bottom.fontSize = size;
            document.getElementById('font-size-value').textContent = `${size}px`;
            drawCanvas();
        }

        function loadTemplate(url) {
            document.getElementById('status-message').textContent = 'Loading template...';
            document.getElementById('status-message').classList.remove('hidden');
            
            // FIX: Set crossOrigin to 'Anonymous' to enable CORS and prevent canvas tainting,
            // allowing image export (toDataURL) to work.
            currentImage.crossOrigin = 'Anonymous';

            currentImage.onload = () => {
                document.getElementById('status-message').classList.add('hidden');
                drawCanvas();
            };
            currentImage.onerror = () => {
                document.getElementById('status-message').textContent = 'Error loading image.';
            };
            currentImage.src = url;
        }

        function handleImageUpload(event) {
            const file = event.target.files[0];
            if (!file) return;

            const reader = new FileReader();
            reader.onload = (e) => {
                loadTemplate(e.target.result);
            };
            reader.readAsDataURL(file);
        }

        // --- Canvas Drawing Functions ---

        function drawText(layer) {
            const { text, yPos, fontSize } = layer;
            
            // Do not draw if text is empty
            if (!text) return; 

            const textColor = document.getElementById('text-color').value;
            const outlineColor = document.getElementById('outline-color').value;
            
            ctx.textAlign = 'center';
            ctx.textBaseline = 'middle';
            ctx.font = `900 ${fontSize}px Impact, Haettenschweiler, 'Arial Narrow Bold', sans-serif`;

            // Draw Outline (Stroke)
            ctx.strokeStyle = outlineColor;
            ctx.lineWidth = fontSize * 0.08; // 8% of font size for thick outline
            ctx.strokeText(text, CANVAS_SIZE / 2, yPos);

            // Draw Fill
            ctx.fillStyle = textColor;
            ctx.fillText(text, CANVAS_SIZE / 2, yPos);
        }

        // Calculates the estimated bounding box for a text layer for hit detection
        function getLayerBoundingBox(layer) {
            const { text, yPos, fontSize } = layer;
            ctx.font = `900 ${fontSize}px Impact, Haettenschweiler, 'Arial Narrow Bold', sans-serif`;
            const metrics = ctx.measureText(text);
            const textWidth = metrics.width;
            const padding = 10; // Extra padding for easier clicking

            return {
                xMin: CANVAS_SIZE / 2 - textWidth / 2 - padding,
                xMax: CANVAS_SIZE / 2 + textWidth / 2 + padding,
                yMin: yPos - fontSize / 2 - padding,
                yMax: yPos + fontSize / 2 + padding
            };
        }


        function drawCanvas() {
            // 1. Clear Canvas
            const isStickerMode = document.getElementById('sticker-mode').checked;
            ctx.clearRect(0, 0, CANVAS_SIZE, CANVAS_SIZE);

            // Set background based on Sticker Mode
            if (!isStickerMode) {
                ctx.fillStyle = '#1f2937'; // Dark gray fallback
                ctx.fillRect(0, 0, CANVAS_SIZE, CANVAS_SIZE);
            }

            // 2. Draw Image
            if (currentImage.complete && currentImage.naturalWidth > 0) {
                const imgWidth = currentImage.naturalWidth;
                const imgHeight = currentImage.naturalHeight;
                const canvasRatio = CANVAS_SIZE / CANVAS_SIZE;
                const imgRatio = imgWidth / imgHeight;

                let drawWidth, drawHeight, offsetX, offsetY;

                if (imgRatio > canvasRatio) { 
                    drawHeight = CANVAS_SIZE;
                    drawWidth = imgWidth * (drawHeight / imgHeight);
                    offsetX = (CANVAS_SIZE - drawWidth) / 2;
                    offsetY = 0;
                } else { 
                    drawWidth = CANVAS_SIZE;
                    drawHeight = imgHeight * (drawWidth / imgWidth);
                    offsetX = 0;
                    offsetY = (CANVAS_SIZE - drawHeight) / 2;
                }

                ctx.drawImage(currentImage, offsetX, offsetY, drawWidth, drawHeight);
            }

            // 3. Draw Text Layers
            drawText(textLayers.top);
            drawText(textLayers.bottom);
        }

        // --- Canvas Interaction (Drag and Drop) ---

        function getMousePos(e) {
            const rect = canvas.getBoundingClientRect();
            // Scale mouse coordinates to canvas coordinates
            const scaleX = canvas.width / rect.width;
            const scaleY = canvas.height / rect.height;

            return {
                x: (e.clientX - rect.left) * scaleX,
                y: (e.clientY - rect.top) * scaleY
            };
        }

        function handleMouseDown(e) {
            const pos = getMousePos(e);
            
            // Check if click is inside the top layer
            if (isPointInLayer(pos, textLayers.top)) {
                activeLayerKey = 'top';
            } 
            // Check if click is inside the bottom layer
            else if (isPointInLayer(pos, textLayers.bottom)) {
                activeLayerKey = 'bottom';
            } else {
                activeLayerKey = null;
            }

            if (activeLayerKey) {
                lastY = pos.y;
                canvas.style.cursor = 'grabbing';
            }
        }

        function handleMouseMove(e) {
            const pos = getMousePos(e);
            
            // Update cursor based on hovering
            if (activeLayerKey) {
                // Dragging in progress
                const dy = pos.y - lastY;
                const layer = textLayers[activeLayerKey];
                
                // Update position, clamped to canvas bounds
                layer.yPos = Math.max(
                    layer.fontSize / 2, // Min Y position (top edge)
                    Math.min(layer.yPos + dy, CANVAS_SIZE - layer.fontSize / 2) // Max Y position (bottom edge)
                );

                lastY = pos.y;
                drawCanvas();
            } else {
                 // Check for hover state
                if (isPointInLayer(pos, textLayers.top) || isPointInLayer(pos, textLayers.bottom)) {
                    canvas.style.cursor = 'grab';
                } else {
                    canvas.style.cursor = 'pointer';
                }
            }
        }

        function handleMouseUp() {
            activeLayerKey = null;
            canvas.style.cursor = 'pointer';
        }

        function isPointInLayer(pos, layer) {
            if (!layer.text) return false;

            const bounds = getLayerBoundingBox(layer);
            return pos.x >= bounds.xMin && 
                   pos.x <= bounds.xMax && 
                   pos.y >= bounds.yMin && 
                   pos.y <= bounds.yMax;
        }

        // Add event listeners for interaction
        canvas.addEventListener('mousedown', handleMouseDown);
        canvas.addEventListener('mousemove', handleMouseMove);
        canvas.addEventListener('mouseup', handleMouseUp);
        canvas.addEventListener('mouseout', handleMouseUp);


        // --- Download Functions ---

        function downloadImage(type) {
            const mimeType = type === 'webp' ? 'image/webp' : 'image/png';
            const fileName = `creation-${Date.now()}.${type}`;
            
            drawCanvas(); // Re-draw canvas one last time to ensure state is correct

            const dataURL = canvas.toDataURL(mimeType);

            const link = document.createElement('a');
            link.href = dataURL;
            link.download = fileName;
            
            document.body.appendChild(link);
            link.click();
            document.body.removeChild(link);
        }

        function generateGif() {
            const status = document.getElementById('status-message');

            // FIX: Add guard clause to check if GIF library is loaded
            if (typeof GIF === 'undefined') {
                status.textContent = 'GIF library is still loading. Please wait a moment and try again.';
                status.classList.remove('hidden');
                setTimeout(() => status.classList.add('hidden'), 5000);
                return;
            }

            const button = document.getElementById('gif-button');
            
            const topText = textLayers.top.text;
            const bottomText = textLayers.bottom.text;
            const baseFontSize = textLayers.top.fontSize;

            if (!topText && !bottomText) {
                status.textContent = 'Please add some text to create a GIF!';
                status.classList.remove('hidden');
                setTimeout(() => status.classList.add('hidden'), 3000);
                return;
            }

            button.disabled = true;
            button.textContent = 'Generating GIF... ⚙️';
            status.textContent = 'Creating animation frames... This may take a moment.';
            status.classList.remove('hidden');

            const gif = new GIF({
                workers: 2,
                quality: 10,
                width: CANVAS_SIZE,
                height: CANVAS_SIZE,
                workerScript: 'https://cdnjs.cloudflare.com/ajax/libs/gif.js/0.2.0/gif.worker.js'
            });

            // 6-Frame Animation: Text Pulse
            const frames = 6;
            for (let i = 0; i < frames; i++) {
                // Calculate pulse effect (font size fluctuation)
                const pulseScale = 1 + (Math.sin(i / frames * 2 * Math.PI) * 0.05); // +/- 5% size change
                const currentFontSize = baseFontSize * pulseScale;

                // Create a temporary layer state for the frame
                const tempLayers = {
                    top: { ...textLayers.top, fontSize: currentFontSize },
                    bottom: { ...textLayers.bottom, fontSize: currentFontSize }
                };

                // 1. Draw Static Image Frame
                ctx.clearRect(0, 0, CANVAS_SIZE, CANVAS_SIZE);
                ctx.fillStyle = document.getElementById('sticker-mode').checked ? 'rgba(0,0,0,0)' : '#1f2937';
                ctx.fillRect(0, 0, CANVAS_SIZE, CANVAS_SIZE);
                if (currentImage.complete && currentImage.naturalWidth > 0) {
                    ctx.drawImage(currentImage, 0, 0, CANVAS_SIZE, CANVAS_SIZE);
                }

                // 2. Draw Text with Pulse Effect
                drawText(tempLayers.top);
                drawText(tempLayers.bottom);

                // Add the current canvas frame to the GIF
                gif.addFrame(canvas, { delay: 150, copy: true }); // 150ms delay per frame (approx 6.7 FPS)
            }

            // Render and Download
            gif.on('finished', function(blob) {
                const url = URL.createObjectURL(blob);
                const link = document.createElement('a');
                link.href = url;
                link.download = `animated-sticker-${Date.now()}.gif`;
                document.body.appendChild(link);
                link.click();
                document.body.removeChild(link);
                URL.revokeObjectURL(url);

                button.disabled = false;
                button.textContent = 'Create GIF';
                status.textContent = 'GIF downloaded successfully!';
                setTimeout(() => status.classList.add('hidden'), 3000);
            });

            gif.render();
        }
    </script>
</body>
</html>
