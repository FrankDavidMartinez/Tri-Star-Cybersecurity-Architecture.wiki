<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Enterprise Risk Management - Interactive Magnification</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        body {
            background-color: #030816;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
            padding: 16px;
        }
        .glass-box {
            position: absolute;
            cursor: pointer;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            border: 1px solid rgba(0, 243, 255, 0.3);
            background: rgba(0, 243, 255, 0.03);
            backdrop-filter: blur(1px);
        }
        .glass-box:hover {
            transform: scale(1.08);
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
    </style>
</head>
<body>

<div class="relative w-[1280px] h-[720px] shadow-2xl border border-cyan-500/30 rounded-xl overflow-hidden select-none">
    <!-- Background Image -->
    <img src="https://github.com/FrankDavidMartinez/Tri-Star-Cybersecurity-Architecture/blob/main/Tri-Star%20Cybersecurity_Architecture_Dashboard2_.jpeg?raw=true" crossorigin="anonymous" alt="Tri-Star Cybersecurity Architecture ERM Hologram" class="w-full h-full object-cover" id="base-image">

    <!-- Interactive Hotspot 1: Top ERM Header Banner -->
    <div class="glass-box rounded-lg" style="top: 2%; left: 32%; width: 36%; height: 15%;" onmousemove="positionPopup(event, 'pop-erm')" onmouseleave="hidePopup('pop-erm')">
        <div id="pop-erm" class="popup-preview">
            <h3 class="text-cyan-400 font-bold border-b border-cyan-500/50 pb-1 mb-2">ENTERPRISE RISK MANAGEMENT</h3>
            <p class="text-xs text-gray-300">Elite Maturity &amp; Board Visibility Dashboard. Integrates Texas CSF, NIST CSF 2.0, CMMC 2.0, and CISA ZTMM/CPGs metrics for continuous governance.</p>
        </div>
    </div>

    <!-- Interactive Hotspot 2: Far Left Top (Tri-Star Plan Heatmap) -->
    <div class="glass-box rounded-md" style="top: 19%; left: 3%; width: 17%; height: 49%;" onmousemove="positionPopup(event, 'pop-tristar')" onmouseleave="hidePopup('pop-tristar')">
        <div id="pop-tristar" class="popup-preview">
            <h3 class="text-cyan-400 font-bold border-b border-cyan-500/50 pb-1 mb-2">TRI-STAR PLAN: OPERATIONAL (Phase 1)</h3>
            <p class="text-xs text-gray-300">Real-time thermal risk heatmaps tracking ZTNA micro-segmentation, edge defense telemetry, and endpoint posture.</p>
        </div>
    </div>

    <!-- Interactive Hotspot 3: Far Left Bottom (Core Regulatory Frameworks - Expanded) -->
    <div class="glass-box rounded-md" style="top: 70%; left: 3%; width: 17%; height: 27%;" onmousemove="positionPopup(event, 'pop-frameworks')" onmouseleave="hidePopup('pop-frameworks')">
        <div id="pop-frameworks" class="popup-preview">
            <h3 class="text-cyan-400 font-bold border-b border-cyan-500/50 pb-1 mb-2">CORE REGULATORY FRAMEWORKS</h3>
            <ul class="text-xs text-gray-300 space-y-1">
                <li>• NIST CSF (Ver 2.0)</li>
                <li>• ISO/IEC 27001</li>
                <li>• COBIT 2019</li>
                <li>• CIS Controls v8</li>
                <li>• Texas CSF</li>
                <li>• CMMC 2.0</li>
                <li>• CISA ZTMM</li>
                <li>• CISA CPGs v2.0</li>
                <li>• ZTNA (NIST SP 800-207)</li>
            </ul>
        </div>
    </div>

    <!-- Interactive Hotspot 4: Second Column Left (K-12 SIS/Payroll) -->
    <div class="glass-box rounded-md" style="top: 19%; left: 21%; width: 16%; height: 49%;" onmousemove="positionPopup(event, 'pop-sis')" onmouseleave="hidePopup('pop-sis')">
        <div id="pop-sis" class="popup-preview">
            <h3 class="text-cyan-400 font-bold border-b border-cyan-500/50 pb-1 mb-2">K-12 SYSTEMS OF SIS/PAYROLL</h3>
            <p class="text-xs text-gray-300">Monitors critical student information systems and payroll databases under zero-trust micro-perimeter constraints.</p>
        </div>
    </div>

    <!-- Interactive Hotspot 5: Right Side Maturity Staircase -->
    <div class="glass-box rounded-md" style="top: 19%; left: 73%; width: 24%; height: 40%;" onmousemove="positionPopup(event, 'pop-maturity')" onmouseleave="hidePopup('pop-maturity')">
        <div id="pop-maturity" class="popup-preview">
            <h3 class="text-cyan-400 font-bold border-b border-cyan-500/50 pb-1 mb-2">ELITE MATURITY &amp; BOARD VISIBILITY</h3>
            <p class="text-xs text-gray-300">Progression staircase from Immature to Elite status, quantifying data-driven risk treatment and operational resilience.</p>
        </div>
    </div>

    <!-- Interactive Hotspot 6: Right Side Reserved Expansion Module -->
    <div class="glass-box rounded-md" style="top: 62%; left: 79%; width: 18%; height: 35%;" onmousemove="positionPopup(event, 'pop-blank')" onmouseleave="hidePopup('pop-blank')">
        <div id="pop-blank" class="popup-preview">
            <h3 class="text-cyan-400 font-bold border-b border-cyan-500/50 pb-1 mb-2">RESERVED EXPANSION MODULE</h3>
            <p class="text-xs text-gray-300">Custom auxiliary telemetry feed ready for secondary district integration or cloud perimeter logging.</p>
        </div>
    </div>

    <!-- Interactive Hotspot 7: Bottom ZTNA Pipeline -->
    <div class="glass-box rounded-md" style="top: 76%; left: 21%; width: 57%; height: 21%;" onmousemove="positionPopup(event, 'pop-ztna')" onmouseleave="hidePopup('pop-ztna')">
        <div id="pop-ztna" class="popup-preview">
            <h3 class="text-cyan-400 font-bold border-b border-cyan-500/50 pb-1 mb-2">ZTNA ARCHITECTURE PIPELINE</h3>
            <ul class="text-xs text-gray-300 space-y-1">
                <li>1. IAM &amp; FIDO2 / MFA</li>
                <li>2. Context-Aware PDP Engine</li>
                <li>3. Device Posture &amp; Telemetry</li>
                <li>4. PEP &amp; Secure Tunnels</li>
                <li>5. Continuous Monitoring &amp; Logging</li>
            </ul>
        </div>
    </div>
</div>

<script>
    function positionPopup(e, id) {
        const popup = document.getElementById(id);
        popup.style.display = 'block';
        const rect = e.currentTarget.getBoundingClientRect();
        let left = e.clientX - rect.left + 20;
        let top = e.clientY - rect.top - 40;

        // Keep right-side popups from clipping off the right edge of the 1280px container
        if (rect.left + left + 330 > window.innerWidth) {
            left = e.clientX - rect.left - 340;
        }
        // Keep bottom popups from clipping off the bottom edge
        if (rect.top + top + popup.offsetHeight > window.innerHeight) {
            top = e.clientY - rect.top - popup.offsetHeight - 10;
        }

        popup.style.left = left + 'px';
        popup.style.top = top + 'px';
    }
    function hidePopup(