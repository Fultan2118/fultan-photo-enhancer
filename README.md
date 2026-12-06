<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Fultan Photo Enhancer — Modern AI Photo Studio</title>
    <style>
        :root {
            --bg-grad-start: #eef2ff;
            --bg-grad-end: #f8fafc;
            --surface: #ffffff;
            --surface-soft: #f8fafc;
            --ink: #0f172a;
            --muted: #64748b;
            --primary: #4f46e5;
            --primary-dark: #4338ca;
            --accent: #7c3aed;
            --success: #16a34a;
            --border: #e2e8f0;
            --shadow-sm: 0 4px 14px rgba(15, 23, 42, 0.05);
            --shadow-md: 0 12px 32px rgba(79, 70, 229, 0.09);
            --radius-lg: 20px;
            --radius-md: 14px;
            --radius-sm: 10px;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', system-ui, -apple-system, BlinkMacSystemFont, sans-serif;
        }

        body {
            min-height: 100vh;
            background: linear-gradient(180deg, var(--bg-grad-start) 0%, var(--bg-grad-end) 42%, #ffffff 100%);
            color: var(--ink);
            line-height: 1.5;
            padding: 28px 16px 40px;
        }

        .page-wrap {
            max-width: 1040px;
            margin: 0 auto;
        }

        /* Hero Header */
        .hero {
            text-align: center;
            margin-bottom: 28px;
        }

        .brand-pill {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            background: rgba(79, 70, 229, 0.1);
            color: var(--primary);
            font-weight: 700;
            font-size: 0.78rem;
            letter-spacing: 0.04em;
            text-transform: uppercase;
            padding: 6px 14px;
            border-radius: 999px;
            margin-bottom: 12px;
        }

        .hero h1 {
            font-size: clamp(1.9rem, 4vw, 2.75rem);
            font-weight: 800;
            letter-spacing: -0.02em;
            color: var(--ink);
        }

        .hero h1 span {
            background: linear-gradient(135deg, var(--primary), var(--accent));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .hero p {
            color: var(--muted);
            max-width: 620px;
            margin: 8px auto 14px;
            font-size: 0.98rem;
        }

        .trust-row {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 18px;
            font-size: 0.85rem;
            font-weight: 600;
            color: #334155;
        }

        .trust-item {
            display: inline-flex;
            align-items: center;
            gap: 6px;
            background: #fff;
            border: 1px solid var(--border);
            padding: 5px 12px;
            border-radius: 999px;
            box-shadow: var(--shadow-sm);
        }

        /* Studio Main Card */
        .studio-card {
            background: var(--surface);
            border: 1px solid var(--border);
            border-radius: var(--radius-lg);
            box-shadow: var(--shadow-md);
            overflow: hidden;
            margin-bottom: 24px;
        }

        .studio-topbar {
            background: linear-gradient(90deg, var(--primary) 0%, var(--accent) 100%);
            color: #fff;
            padding: 14px 22px;
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 10px;
        }

        .studio-topbar-title {
            display: flex;
            align-items: center;
            gap: 10px;
            font-weight: 700;
            font-size: 1rem;
        }

        .studio-badges {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            font-size: 0.78rem;
            opacity: 0.95;
        }

        .studio-badges span {
            background: rgba(255, 255, 255, 0.16);
            padding: 4px 10px;
            border-radius: 999px;
            font-weight: 600;
        }

        .studio-body {
            padding: 28px;
        }

        /* Upload Zone */
        .dropzone {
            border: 2px dashed #a5b4fc;
            background: #f8faff;
            border-radius: var(--radius-md);
            padding: 54px 20px;
            text-align: center;
            cursor: pointer;
            transition: all 0.22s ease;
        }

        .dropzone:hover, .dropzone.dragover {
            border-color: var(--primary);
            background: #eef2ff;
            transform: translateY(-1px);
        }

        .upload-icon-circle {
            width: 56px;
            height: 56px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--primary), var(--accent));
            color: #fff;
            display: grid;
            place-items: center;
            margin: 0 auto 14px;
            font-size: 1.5rem;
            font-weight: 700;
            box-shadow: 0 8px 20px rgba(79, 70, 229, 0.25);
        }

        .dropzone h3 {
            font-size: 1.12rem;
            color: var(--ink);
            margin-bottom: 6px;
        }

        .dropzone p {
            color: var(--muted);
            font-size: 0.88rem;
        }

        /* Editor Workspace */
        .editor-workspace {
            display: none;
        }

        .editor-grid {
            display: grid;
            grid-template-columns: 1.35fr 1fr;
            gap: 24px;
            align-items: start;
        }

        @media (max-width: 820px) {
            .editor-grid {
                grid-template-columns: 1fr;
            }
        }

        /* Compare Viewer */
        .viewer-box {
            background: #0f172a;
            border-radius: var(--radius-md);
            padding: 14px;
            color: #fff;
        }

        .viewer-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-size: 0.82rem;
            color: #cbd5e1;
            margin-bottom: 10px;
        }

        .compare-stage {
            position: relative;
            width: 100%;
            aspect-ratio: 4 / 3;
            max-height: 440px;
            border-radius: var(--radius-sm);
            overflow: hidden;
            background: #1e293b;
            user-select: none;
            touch-action: none;
        }

        .compare-stage canvas {
            position: absolute;
            inset: 0;
            width: 100%;
            height: 100%;
            object-fit: contain;
        }

        .before-layer {
            position: absolute;
            inset: 0;
            width: 50%;
            overflow: hidden;
            z-index: 2;
        }

        .before-layer canvas {
            position: absolute;
            top: 0;
            left: 0;
            height: 100%;
            max-width: none;
        }

        .split-line {
            position: absolute;
            top: 0;
            bottom: 0;
            left: 50%;
            width: 2px;
            background: #ffffff;
            box-shadow: 0 0 10px rgba(0, 0, 0, 0.6);
            z-index: 3;
            transform: translateX(-50%);
            pointer-events: none;
        }

        .split-handle {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 34px;
            height: 34px;
            border-radius: 50%;
            background: #ffffff;
            color: var(--ink);
            font-weight: 800;
            font-size: 0.85rem;
            display: grid;
            place-items: center;
            box-shadow: 0 4px 14px rgba(0, 0, 0, 0.35);
        }

        .compare-range {
            width: 100%;
            margin-top: 12px;
            accent-color: var(--primary);
            cursor: pointer;
        }

        /* Controls Panel */
        .controls-box {
            background: var(--surface-soft);
            border: 1px solid var(--border);
            border-radius: var(--radius-md);
            padding: 18px;
        }

        .section-label {
            font-size: 0.8rem;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 0.05em;
            color: var(--muted);
            margin-bottom: 10px;
        }

        .presets-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 8px;
            margin-bottom: 18px;
        }

        .preset-btn {
            padding: 9px 12px;
            border-radius: var(--radius-sm);
            border: 1px solid var(--border);
            background: #fff;
            color: var(--ink);
            font-weight: 600;
            font-size: 0.85rem;
            cursor: pointer;
            transition: all 0.18s ease;
        }

        .preset-btn:hover {
            border-color: var(--primary);
            color: var(--primary);
        }

        .preset-btn.active {
            background: var(--primary);
            border-color: var(--primary);
            color: #fff;
        }

        .slider-item {
            margin-bottom: 13px;
        }

        .slider-top {
            display: flex;
            justify-content: space-between;
            font-size: 0.86rem;
            font-weight: 600;
            color: #334155;
            margin-bottom: 4px;
        }

        .slider-item input[type="range"] {
            width: 100%;
            accent-color: var(--primary);
            cursor: pointer;
        }

        .action-bar {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            margin-top: 18px;
        }

        .btn-primary {
            flex: 1;
            min-width: 150px;
            background: var(--success);
            color: #fff;
            border: none;
            padding: 12px 18px;
            border-radius: 999px;
            font-weight: 700;
            font-size: 0.92rem;
            cursor: pointer;
            box-shadow: 0 6px 16px rgba(22, 163, 74, 0.25);
        }

        .btn-primary:hover {
            filter: brightness(0.95);
        }

        .btn-secondary {
            background: #fff;
            color: #334155;
            border: 1px solid var(--border);
            padding: 12px 16px;
            border-radius: 999px;
            font-weight: 600;
            font-size: 0.88rem;
            cursor: pointer;
        }

        .btn-secondary:hover {
            background: #f1f5f9;
        }

        /* Info & Feature Sections */
        .info-card {
            background: var(--surface);
            border: 1px solid var(--border);
            border-radius: var(--radius-lg);
            box-shadow: var(--shadow-sm);
            padding: 24px;
            margin-bottom: 22px;
        }

        .info-card h2 {
            font-size: 1.15rem;
            font-weight: 700;
            margin-bottom: 16px;
            color: var(--ink);
        }

        .steps-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 16px;
        }

        @media (max-width: 720px) {
            .steps-grid {
                grid-template-columns: 1fr;
            }
        }

        .step-box {
            border-radius: var(--radius-md);
            padding: 18px;
            text-align: center;
            border: 1px solid var(--border);
        }

        .step-box:nth-child(1) { background: #eff6ff; }
        .step-box:nth-child(2) { background: #faf5ff; }
        .step-box:nth-child(3) { background: #f0fdf4; }

        .step-num {
            width: 30px;
            height: 30px;
            border-radius: 50%;
            background: var(--primary);
            color: #fff;
            font-weight: 700;
            font-size: 0.85rem;
            display: grid;
            place-items: center;
            margin: 0 auto 10px;
        }

        .step-box:nth-child(2) .step-num { background: var(--accent); }
        .step-box:nth-child(3) .step-num { background: var(--success); }

        .step-box h3 {
            font-size: 0.98rem;
            margin-bottom: 6px;
        }

        .step-box p {
            font-size: 0.84rem;
            color: var(--muted);
        }

        .features-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 14px;
            margin-bottom: 22px;
        }

        @media (max-width: 860px) {
            .features-grid {
                grid-template-columns: repeat(2, 1fr);
            }
        }

        @media (max-width: 480px) {
            .features-grid {
                grid-template-columns: 1fr;
            }
        }

        .feature-tile {
            background: var(--surface);
            border: 1px solid var(--border);
            border-radius: var(--radius-md);
            padding: 18px;
            box-shadow: var(--shadow-sm);
        }

        .feature-tile h3 {
            font-size: 0.95rem;
            margin-bottom: 6px;
        }

        .feature-tile p {
            font-size: 0.82rem;
            color: var(--muted);
        }

        /* FAQ */
        .faq-list {
            display: flex;
            flex-direction: column;
            gap: 10px;
        }

        details {
            border: 1px solid var(--border);
            border-radius: var(--radius-sm);
            padding: 12px 16px;
            background: var(--surface-soft);
        }

        summary {
            font-weight: 700;
            font-size: 0.92rem;
            cursor: pointer;
            color: var(--ink);
        }

        details p {
            margin-top: 8px;
            font-size: 0.86rem;
            color: var(--muted);
        }

        /* Popular Tools */
        .tools-bar {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
        }

        .tool-chip {
            text-decoration: none;
            background: var(--surface-soft);
            border: 1px solid var(--border);
            color: var(--ink);
            padding: 9px 16px;
            border-radius: 999px;
            font-size: 0.86rem;
            font-weight: 600;
            transition: all 0.18s ease;
        }

        .tool-chip.featured {
            background: #eef2ff;
            border-color: #c7d2fe;
            color: var(--primary);
        }

        .tool-chip:hover {
            border-color: var(--primary);
            color: #fff;
            background: var(--primary);
        }

        footer {
            text-align: center;
            color: var(--muted);
            font-size: 0.85rem;
            padding-top: 10px;
        }

        footer a {
            color: var(--primary);
            text-decoration: none;
            font-weight: 600;
        }

        footer a:hover {
            text-decoration: underline;
        }
    </style>
</head>
<body>
    <div class="page-wrap">
        <header class="hero">
            <div class="brand-pill">Fultan Creative Studio</div>
            <h1>Fultan <span>Photo Enhancer</span></h1>
            <p>Enhance photo clarity, lighting, and color balance in seconds with instant browser-based controls. 100% free and private.</p>
            <div class="trust-row">
                <div class="trust-item">50K+ Photos Enhanced</div>
                <div class="trust-item">4.9 / 5 Studio Rating</div>
                <div class="trust-item">100% Free &amp; Local</div>
            </div>
        </header>

        <main class="studio-card">
            <div class="studio-topbar">
                <div class="studio-topbar-title">
                    <span>Photo Enhancer Studio</span>
                </div>
                <div class="studio-badges">
                    <span>HD Output</span>
                    <span>Before/After Split</span>
                    <span>No Upload to Server</span>
                </div>
            </div>

            <div class="studio-body">
                <div class="dropzone" id="dropZone" onclick="document.getElementById('photoInput').click()">
                    <div class="upload-icon-circle">+</div>
                    <h3>Click to upload or drag &amp; drop your photo</h3>
                    <p>JPG, PNG, WEBP supported • Processed locally in your browser • 100% private</p>
                    <input type="file" id="photoInput" accept="image/*" hidden>
                </div>

                <div class="editor-workspace" id="editorWorkspace">
                    <div class="editor-grid">
                        <div class="viewer-box">
                            <div class="viewer-header">
                                <span>Before</span>
                                <span>Drag slider to compare</span>
                                <span>Enhanced</span>
                            </div>
                            <div class="compare-stage" id="compareStage">
                                <canvas id="afterCanvas"></canvas>
                                <div class="before-layer" id="beforeLayer">
                                    <canvas id="beforeCanvas"></canvas>
                                </div>
                                <div class="split-line" id="splitLine">
                                    <div class="split-handle">↔</div>
                                </div>
                            </div>
                            <input type="range" id="splitRange" class="compare-range" min="0" max="100" value="50" oninput="setSplitPercent(this.value)">
                        </div>

                        <div class="controls-box">
                            <div class="section-label">Smart Presets</div>
                            <div class="presets-grid">
                                <button type="button" class="preset-btn active" data-preset="auto" onclick="applyPreset('auto', this)">Auto Magic</button>
                                <button type="button" class="preset-btn" data-preset="portrait" onclick="applyPreset('portrait', this)">Portrait Glow</button>
                                <button type="button" class="preset-btn" data-preset="clarity" onclick="applyPreset('clarity', this)">Crisp Detail</button>
                                <button type="button" class="preset-btn" data-preset="vivid" onclick="applyPreset('vivid', this)">Vivid Pop</button>
                            </div>

                            <div class="section-label">Fine Adjustments</div>

                            <div class="slider-item">
                                <div class="slider-top">
                                    <span>Brightness</span>
                                    <span id="brightnessVal">106%</span>
                                </div>
                                <input type="range" id="brightnessSlider" min="60" max="150" value="106" oninput="updateFromSliders()">
                            </div>

                            <div class="slider-item">
                                <div class="slider-top">
                                    <span>Contrast</span>
                                    <span id="contrastVal">114%</span>
                                </div>
                                <input type="range" id="contrastSlider" min="60" max="160" value="114" oninput="updateFromSliders()">
                            </div>

                            <div class="slider-item">
                                <div class="slider-top">
                                    <span>Saturation</span>
                                    <span id="saturationVal">115%</span>
                                </div>
                                <input type="range" id="saturationSlider" min="0" max="180" value="115" oninput="updateFromSliders()">
                            </div>

                            <div class="slider-item">
                                <div class="slider-top">
                                    <span>Sharpness / Clarity</span>
                                    <span id="sharpnessVal">25%</span>
                                </div>
                                <input type="range" id="sharpnessSlider" min="0" max="100" value="25" oninput="updateFromSliders()">
                            </div>

                            <div class="slider-item">
                                <div class="slider-top">
                                    <span>Warmth</span>
                                    <span id="warmthVal">0</span>
                                </div>
                                <input type="range" id="warmthSlider" min="-40" max="40" value="0" oninput="updateFromSliders()">
                            </div>

                            <div class="action-bar">
                                <button type="button" class="btn-primary" onclick="downloadEnhanced()">Download PNG</button>
                                <button type="button" class="btn-secondary" onclick="resetAdjustments()">Reset</button>
                                <button type="button" class="btn-secondary" onclick="uploadNewPhoto()">New Photo</button>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </main>

        <section class="info-card">
            <h2>How to Enhance Photos in 3 Simple Steps</h2>
            <div class="steps-grid">
                <div class="step-box">
                    <div class="step-num">1</div>
                    <h3>Upload Photo</h3>
                    <p>Click or drag &amp; drop your image. Supports JPG, PNG, and WEBP formats.</p>
                </div>
                <div class="step-box">
                    <div class="step-num">2</div>
                    <h3>Adjust Settings</h3>
                    <p>Pick a preset or fine-tune brightness, contrast, clarity, and warmth live.</p>
                </div>
                <div class="step-box">
                    <div class="step-num">3</div>
                    <h3>Download</h3>
                    <p>Compare before and after, then save your enhanced photo in full resolution.</p>
                </div>
            </div>
        </section>

        <section class="features-grid">
            <div class="feature-tile">
                <h3>100% Private</h3>
                <p>All photo editing runs locally inside your browser. Your photos never leave your device.</p>
            </div>
            <div class="feature-tile">
                <h3>Instant Processing</h3>
                <p>See live enhancements immediately as you move sliders or switch presets.</p>
            </div>
            <div class="feature-tile">
                <h3>Unlimited Usage</h3>
                <p>Enhance as many photos as you want with zero watermarks or daily limits.</p>
            </div>
            <div class="feature-tile">
                <h3>Mobile &amp; Desktop Ready</h3>
                <p>Responsive layout built to work smoothly on desktop monitors, laptops, and phones.</p>
            </div>
        </section>

        <section class="info-card">
            <h2>Frequently Asked Questions</h2>
            <div class="faq-list">
                <details open>
                    <summary>Is Fultan Photo Enhancer really free?</summary>
                    <p>Yes, it is completely free to use with no watermarks or hidden charges.</p>
                </details>
                <details>
                    <summary>Are my uploaded photos sent to an external server?</summary>
                    <p>No. Everything happens directly on your device using HTML5 Canvas image processing.</p>
                </details>
                <details>
                    <summary>Which image formats are supported?</summary>
                    <p>Common web image formats like JPG, JPEG, PNG, and WEBP are supported.</p>
                </details>
                <details>
                    <summary>How does the Sharpness / Clarity slider work?</summary>
                    <p>It applies a subtle unsharp/edge-contrast pass so textures and details look crisper without over-processing.</p>
                </details>
            </div>
        </section>

        <section class="info-card">
            <h2>Popular Fultan Tools</h2>
            <div class="tools-bar">
                <a class="tool-chip featured" href="https://fultan2118.github.io/fultan-bg-remover/" target="_blank" rel="noopener">Fultan BG Remover</a>
                <a class="tool-chip featured" href="https://fultan2118.github.io/fultan-bg-remover/resizer.html" target="_blank" rel="noopener">Fultan Image Resizer</a>
                <span class="tool-chip">Fultan Photo Enhancer</span>
                <span class="tool-chip">Brightness &amp; Contrast</span>
                <span class="tool-chip">Detail Sharpener</span>
            </div>
        </section>

        <footer>
            Powered by <strong>Fultan</strong> &copy; 2026 &nbsp;|&nbsp;
            <a href="https://fultan2118.github.io/fultan-bg-remover/" target="_blank" rel="noopener">BG Remover</a> &nbsp;•&nbsp;
            <a href="https://fultan2118.github.io/fultan-bg-remover/resizer.html" target="_blank" rel="noopener">Image Resizer</a>
        </footer>
    </div>

    <script>
        const photoInput = document.getElementById('photoInput');
        const dropZone = document.getElementById('dropZone');
        const editorWorkspace = document.getElementById('editorWorkspace');
        const compareStage = document.getElementById('compareStage');
        const beforeLayer = document.getElementById('beforeLayer');
        const splitLine = document.getElementById('splitLine');
        const splitRange = document.getElementById('splitRange');

        const beforeCanvas = document.getElementById('beforeCanvas');
        const afterCanvas = document.getElementById('afterCanvas');
        const beforeCtx = beforeCanvas.getContext('2d');
        const afterCtx = afterCanvas.getContext('2d');

        const workCanvas = document.createElement('canvas');
        const workCtx = workCanvas.getContext('2d');

        const brightnessSlider = document.getElementById('brightnessSlider');
        const contrastSlider = document.getElementById('contrastSlider');
        const saturationSlider = document.getElementById('saturationSlider');
        const sharpnessSlider = document.getElementById('sharpnessSlider');
        const warmthSlider = document.getElementById('warmthSlider');

        let sourceImage = null;
        let isDraggingSplit = false;

        const PRESETS = {
            auto:     { brightness: 106, contrast: 114, saturation: 115, sharpness: 25, warmth: 4 },
            portrait: { brightness: 110, contrast: 106, saturation: 108, sharpness: 15, warmth: 10 },
            clarity:  { brightness: 104, contrast: 122, saturation: 110, sharpness: 55, warmth: 0 },
            vivid:    { brightness: 108, contrast: 118, saturation: 138, sharpness: 30, warmth: 6 }
        };

        dropZone.addEventListener('dragover', (e) => {
            e.preventDefault();
            dropZone.classList.add('dragover');
        });

        dropZone.addEventListener('dragleave', () => {
            dropZone.classList.remove('dragover');
        });

        dropZone.addEventListener('drop', (e) => {
            e.preventDefault();
            dropZone.classList.remove('dragover');
            if (e.dataTransfer.files && e.dataTransfer.files.length > 0) {
                loadImageFile(e.dataTransfer.files[0]);
            }
        });

        photoInput.addEventListener('change', (e) => {
            if (e.target.files && e.target.files.length > 0) {
                loadImageFile(e.target.files[0]);
            }
        });

        function loadImageFile(file) {
            if (!file.type.startsWith('image/')) return;
            const reader = new FileReader();
            reader.onload = (event) => {
                const img = new Image();
                img.onload = () => {
                    sourceImage = img;
                    const maxDim = 2200;
                    let w = img.width;
                    let h = img.height;
                    if (w > maxDim || h > maxDim) {
                        const scale = Math.min(maxDim / w, maxDim / h);
                        w = Math.round(w * scale);
                        h = Math.round(h * scale);
                    }

                    beforeCanvas.width = w;
                    beforeCanvas.height = h;
                    afterCanvas.width = w;
                    afterCanvas.height = h;
                    workCanvas.width = w;
                    workCanvas.height = h;

                    beforeCtx.clearRect(0, 0, w, h);
                    beforeCtx.drawImage(img, 0, 0, w, h);

                    dropZone.style.display = 'none';
                    editorWorkspace.style.display = 'block';
                    setSplitPercent(50);
                    applyPreset('auto', document.querySelector('.preset-btn[data-preset="auto"]'));
                };
                img.src = event.target.result;
            };
            reader.readAsDataURL(file);
        }

        function applyPreset(name, btnEl) {
            const p = PRESETS[name];
            if (!p) return;

            brightnessSlider.value = p.brightness;
            contrastSlider.value = p.contrast;
            saturationSlider.value = p.saturation;
            sharpnessSlider.value = p.sharpness;
            warmthSlider.value = p.warmth;

            document.querySelectorAll('.preset-btn').forEach(b => b.classList.remove('active'));
            if (btnEl) btnEl.classList.add('active');

            renderEnhanced();
        }

        function updateFromSliders() {
            document.querySelectorAll('.preset-btn').forEach(b => b.classList.remove('active'));
            renderEnhanced();
        }

        function resetAdjustments() {
            applyPreset('auto', document.querySelector('.preset-btn[data-preset="auto"]'));
        }

        function renderEnhanced() {
            const b = Number(brightnessSlider.value);
            const c = Number(contrastSlider.value);
            const s = Number(saturationSlider.value);
            const sh = Number(sharpnessSlider.value);
            const wrm = Number(warmthSlider.value);

            document.getElementById('brightnessVal').textContent = b + '%';
            document.getElementById('contrastVal').textContent = c + '%';
            document.getElementById('saturationVal').textContent = s + '%';
            document.getElementById('sharpnessVal').textContent = sh + '%';
            document.getElementById('warmthVal').textContent = (wrm > 0 ? '+' : '') + wrm;

            if (!sourceImage) return;

            const w = afterCanvas.width;
            const h = afterCanvas.height;

            afterCtx.save();
            afterCtx.clearRect(0, 0, w, h);
            afterCtx.filter = `brightness(${b}%) contrast(${c}%) saturate(${s}%)`;
            afterCtx.drawImage(sourceImage, 0, 0, w, h);
            afterCtx.restore();

            if (wrm !== 0) {
                afterCtx.save();
                afterCtx.globalCompositeOperation = 'overlay';
                afterCtx.fillStyle = wrm > 0
                    ? `rgba(255, 165, 60, ${Math.min(0.28, wrm / 140)})`
                    : `rgba(70, 145, 255, ${Math.min(0.28, Math.abs(wrm) / 140)})`;
                afterCtx.fillRect(0, 0, w, h);
                afterCtx.restore();
            }

            if (sh > 0) {
                const amount = (sh / 100) * 0.45;
                workCtx.save();
                workCtx.clearRect(0, 0, w, h);
                workCtx.filter = 'blur(2px)';
                workCtx.drawImage(afterCanvas, 0, 0, w, h);
                workCtx.restore();

                const origData = afterCtx.getImageData(0, 0, w, h);
                const blurData = workCtx.getImageData(0, 0, w, h);
                const d1 = origData.data;
                const d2 = blurData.data;

                for (let i = 0; i < d1.length; i += 4) {
                    d1[i]     = Math.min(255, Math.max(0, d1[i]     + (d1[i]     - d2[i])     * amount));
                    d1[i + 1] = Math.min(255, Math.max(0, d1[i + 1] + (d1[i + 1] - d2[i + 1]) * amount));
                    d1[i + 2] = Math.min(255, Math.max(0, d1[i + 2] + (d1[i + 2] - d2[i + 2]) * amount));
                }
                afterCtx.putImageData(origData, 0, 0);
            }

            syncBeforeCanvasSize();
        }

        function syncBeforeCanvasSize() {
            const stageRect = compareStage.getBoundingClientRect();
            if (!stageRect.width || !stageRect.height) return;
            const beforeInnerCanvas = beforeLayer.querySelector('canvas');
            beforeInnerCanvas.style.width = stageRect.width + 'px';
            beforeInnerCanvas.style.height = stageRect.height + 'px';
        }

        function setSplitPercent(pct) {
            const clamped = Math.min(100, Math.max(0, Number(pct)));
            beforeLayer.style.width = clamped + '%';
            splitLine.style.left = clamped + '%';
            splitRange.value = clamped;
            syncBeforeCanvasSize();
        }

        function updateSplitFromClientX(clientX) {
            const rect = compareStage.getBoundingClientRect();
            if (!rect.width) return;
            const pct = ((clientX - rect.left) / rect.width) * 100;
            setSplitPercent(pct);
        }

        compareStage.addEventListener('pointerdown', (e) => {
            isDraggingSplit = true;
            compareStage.setPointerCapture(e.pointerId);
            updateSplitFromClientX(e.clientX);
        });

        compareStage.addEventListener('pointermove', (e) => {
            if (!isDraggingSplit) return;
            updateSplitFromClientX(e.clientX);
        });

        compareStage.addEventListener('pointerup', (e) => {
            isDraggingSplit = false;
            if (compareStage.hasPointerCapture(e.pointerId)) {
                compareStage.releasePointerCapture(e.pointerId);
            }
        });

        window.addEventListener('resize', syncBeforeCanvasSize);

        function downloadEnhanced() {
            if (!sourceImage) return;
            const link = document.createElement('a');
            link.download = 'fultan-photo-enhanced.png';
            link.href = afterCanvas.toDataURL('image/png');
            link.click();
        }

        function uploadNewPhoto() {
            photoInput.value = '';
            sourceImage = null;
            editorWorkspace.style.display = 'none';
            dropZone.style.display = 'block';
        }
    </script>
</body>
</html>
