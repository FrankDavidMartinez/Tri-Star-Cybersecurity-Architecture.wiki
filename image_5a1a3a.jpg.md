<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Enterprise Risk Management - Interactive Magnification</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        .glass-box {
            position: absolute;
            cursor: pointer;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            border: 1px solid rgba(0, 243, 255, 0.3);
            background: rgba(0, 243, 255, 0.03);
            backdrop-filter: blur(1px);
        }
        .glass-box:hover {
            transform: scale(1.15);
            z-index: 50;
            border-color: rgba(0, 243, 255, 0.9);
            background: rgba(0, 243, 255, 0.15);
            box-shadow: 0 0 30px rgba(0, 243, 255, 0.6), inset 0 0 15px rgba(0, 243, 255, 0.3);
        }
        .popup-preview {
            position: absolute;
            display: none;
            pointer-events: none;
            z-index: 100;
            background: rgba(5, 13, 30, 0.95);
            border: 2px solid #00f3ff;
            box-shadow: 0 0 25px rgba(0, 243, 255, 0.7);
            border-radius: 8px;
            padding: 16px;
            width: 320px;
            color: white;
            font-family: monospace;
            backdrop-filter: blur(12px);
        }
        .glass-box:hover ~ .popup-preview,
        .glass-box:hover .popup-preview {
            display: block;
        }
    </style>
</head>
<body class="bg-gray-950 flex items-center justify-center min-h-screen m-0 overflow-hidden">

    <div class="relative w-[1280px] h-[720px] shadow-2xl border border-cyan-500/30 rounded-xl overflow-hidden select-none">
        <!-- Background Image -->
        <img src="https://github.com/FrankDavidMartinez/Tri-Star-Cybersecurity-Architecture/blob/main/image_5a1a3a.jpg" crossorigin="anonymous" alt="ERM Hologram" class="w-full h-full object-cover" id="base-image">
        
        <!-- Fallback if image link needs local reference: replace src with your image filename if running locally -->
        <script>
            // Automatically use the current image state if viewing locally
            document.getElementById('base-image').src = window.location.href.includes('file') ? 'image.jpg' : document.getElementById('base-image').src;
        </script>

        <!-- Interactive Hotspot 1: Top ERM Header Banner -->
        <div class="glass-box rounded-lg" style="top: 2%; left: 35%; width: 30%; height: 14%;" onmousemove="positionPopup(event, 'pop-erm')" onmouseleave="hidePopup('pop-erm')">
            <div id="pop-erm" class="popup-preview">
                <h3 class="text-cyan-400 font-bold border-b border-cyan-500/50 pb-1 mb-2">ENTERPRISE RISK MANAGEMENT</h3>
                <p class="text-xs text-gray-300">Elite Maturity & Board Visibility Dashboard. Integrates Texas CSF, NIST CSF 2.0, and CISA CMMI metrics for continuous governance.</p>
            </div>
        </div>

        <!-- Interactive Hotspot 2: Far Left Top (Tri-Star Plan Heatmap) -->
        <div class="glass-box rounded-md" style="top: 15%; left: 4%; width: 14%; height: 42%;" onmousemove="positionPopup(event, 'pop-tristar')" onmouseleave="hidePopup('pop-tristar')">
            <div id="pop-tristar" class="popup-preview">
                <h3 class="text-cyan-400 font-bold border-b border-cyan-500/50 pb-1 mb-2">TRI-STAR PLAN: OPERATIONAL (Phase 1)</h3>
                <p class="text-xs text-gray-300">Real-time thermal risk heatmaps tracking ZTNA micro-segmentation, edge defense telemetry, and endpoint posture.</p>
            </div>
        </div>

        <!-- Interactive Hotspot 3: Far Left Bottom (Core Regulatory Frameworks) -->
        <div class="glass-box rounded-md" style="top: 59%; left: 4%; width: 14%; height: 38%;" onmousemove="positionPopup(event, 'pop-frameworks')" onmouseleave="hidePopup('pop-frameworks')">
            <div id="pop-frameworks" class="popup-preview">
                <h3 class="text-cyan-400 font-bold border-b border-cyan-500/50 pb-1 mb-2">CORE REGULATORY FRAMEWORKS</h3>
                <ul class="text-xs text-gray-300 space-y-1">
                    <li>• NIST CSF (Ver 2.0)</li>
                    <li>• ISO/IEC 27001</li>
                    <li>• COBIT 2019</li>
                    <li>• CIS CONTROLS</li>
                    <li>• Texas CSF</li>
                    <li>• CISA CMMI</li>
                </ul>
            </div>
        </div>

        <!-- Interactive Hotspot 4: Second Column Left (K-12 SIS/Payroll) -->
        <div class="glass-box rounded-md" style="top: 15%; left: 20%; width: 18%; height: 42%;" onmousemove="positionPopup(event, 'pop-sis')" onmouseleave="hidePopup('pop-sis')">
            <div id="pop-sis" class="popup-preview">
                <h3 class="text-cyan-400 font-bold border-b border-cyan-500/50 pb-1 mb-2">K-12 SYSTEMS OF SIS/PAYROLL</h3>
                <p class="text-xs text-gray-300">Monitors critical student information systems and payroll databases under zero-trust micro-perimeter constraints.</p>
            </div>
        </div>

        <!-- Interactive Hotspot 5: Right Side Maturity Staircase -->
        <div class="glass-box rounded-md" style="top: 13%; left: 74%; width: 16%; height: 35%;" onmousemove="positionPopup(event, 'pop-maturity')" onmouseleave="hidePopup('pop-maturity')">
            <div id="pop-maturity" class="popup-preview">
                <h3 class="text-cyan-400 font-bold border-b border-cyan-500/50 pb-1 mb-2">ELITE MATURITY & BOARD VISIBILITY</h3>
                <p class="text-xs text-gray-300">Progression staircase from Immature to Elite status, quantifying data-driven risk treatment and operational resilience.</p>
            </div>
        </div>

        <!-- Interactive Hotspot 6: Right Side Blank Box -->
        <div class="glass-box rounded-md" style="top: 51%; left: 81%; width: 15%; height: 38%;" onmousemove="positionPopup(event, 'pop-blank')" onmouseleave="hidePopup('pop-blank')">
            <div id="pop-blank" class="popup-preview">
                <h3 class="text-cyan-400 font-bold border-b border-cyan-500/50 pb-1 mb-2">RESERVED EXPANSION MODULE</h3>
                <p class="text-xs text-gray-300">Custom auxiliary telemetry feed ready for secondary district integration or cloud perimeter logging.</p>
            </div>
        </div>

        <!-- Interactive Hotspot 7: Bottom ZTNA Pipeline -->
        <div class="glass-box rounded-md" style="top: 73%; left: 24%; width: 55%; height: 23%;" onmousemove="positionPopup(event, 'pop-ztna')" onmouseleave="hidePopup('pop-ztna')">
            <div id="pop-ztna" class="popup-preview">
                <h3 class="text-cyan-400 font-bold border-b border-cyan-500/50 pb-1 mb-2">ZTNA ARCHITECTURE PIPELINE</h3>
                <ul class="text-xs text-gray-300 space-y-1">
                    <li>1. IAM & FIDO2 / MFA</li>
                    <li>2. Context-Aware PDP Engine</li>
                    <li>3. Device Posture & Telemetry</li>
                    <li>4. PEP & Secure Tunnels</li>
                    <li>5. Continuous Monitoring & Logging</li>
                </ul>
            </div>
        </div>
    </div>

    <script>
        function positionPopup(e, id) {
            const popup = document.getElementById(id);
            popup.style.display = 'block';
            const rect = e.currentTarget.getBoundingClientRect();
            popup.style.left = (e.clientX - rect.left + 20) + 'px';
            popup.style.top = (e.clientY - rect.top - 40) + 'px';
        }
        function hidePopup(id) {
            document.getElementById(id).style.display = 'none';
        }
    </script>
</body>
</html>