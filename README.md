# apology4lata.githun.io

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>I'm Sorry - Interactive Apology Card</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Dancing Script for romantic cursive, Quicksand for friendly rounded sans-serif -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@600;700&family=Quicksand:wght@400;500;600;700&display=swap" rel="stylesheet">
    
    <style>
        /* Base Typography & Theme Variables */
        :root {
            --font-cursive: 'Dancing Script', cursive;
            --font-sans: 'Quicksand', sans-serif;
        }

        body {
            font-family: var(--font-sans);
            margin: 0;
            padding: 0;
            min-height: 100vh;
            background: linear-gradient(135deg, #ffeef5 0%, #f3e8ff 48%, #fff8eb 100%);
            overflow-x: hidden;
            user-select: none;
            -webkit-tap-highlight-color: transparent;
        }

        .font-cursive {
            font-family: var(--font-cursive);
        }

        /* Neumorphic / Claymorphic Main Card Container */
        .neu-card {
            background: linear-gradient(145deg, #ffffff, #f3f3f7);
            border-radius: 34px;
            box-shadow: 
                20px 20px 60px rgba(214, 195, 224, 0.45),
                -20px -20px 60px rgba(255, 255, 255, 0.9),
                inset 0 2px 4px rgba(255, 255, 255, 0.9),
                inset 0 -3px 8px rgba(226, 218, 235, 0.4);
            border: 1px solid rgba(255, 255, 255, 0.8);
            transition: transform 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
        }

        /* Recessed Inner Illustration Windows */
        .neu-inset-pink {
            background: linear-gradient(145deg, #ffd6e7, #ffeaf2);
            box-shadow: 
                inset 6px 6px 14px rgba(225, 165, 192, 0.45),
                inset -6px -6px 14px rgba(255, 255, 255, 0.85),
                0 4px 10px rgba(255, 255, 255, 0.5);
        }

        .neu-inset-lavender {
            background: linear-gradient(145deg, #e5d4ff, #f3ebff);
            box-shadow: 
                inset 6px 6px 14px rgba(182, 155, 224, 0.42),
                inset -6px -6px 14px rgba(255, 255, 255, 0.85),
                0 4px 10px rgba(255, 255, 255, 0.5);
        }

        .neu-inset-cream {
            background: linear-gradient(145deg, #fff4f8, #ffffff);
            box-shadow: 
                inset 5px 5px 12px rgba(226, 198, 212, 0.38),
                inset -5px -5px 12px rgba(255, 255, 255, 0.9);
        }

        /* Tactile Claymorphic / Neumorphic Pill Buttons */
        .btn-clay-pink {
            background: linear-gradient(145deg, #ff9ebb, #ff7aa2);
            color: #ffffff;
            box-shadow: 
                6px 6px 14px rgba(255, 122, 162, 0.35),
                -4px -4px 10px rgba(255, 255, 255, 0.85),
                inset 0 2px 3px rgba(255, 255, 255, 0.5);
            transition: all 0.2s cubic-bezier(0.34, 1.56, 0.64, 1);
        }
        .btn-clay-pink:hover {
            transform: translateY(-2px) scale(1.02);
            box-shadow: 
                8px 10px 18px rgba(255, 122, 162, 0.42),
                -4px -4px 10px rgba(255, 255, 255, 0.9),
                inset 0 2px 3px rgba(255, 255, 255, 0.6);
        }
        .btn-clay-pink:active {
            transform: translateY(1px) scale(0.97);
            box-shadow: 
                inset 4px 4px 8px rgba(204, 78, 117, 0.4),
                inset -3px -3px 6px rgba(255, 179, 202, 0.5);
        }

        .btn-clay-lavender {
            background: linear-gradient(145deg, #b892ff, #9d6bff);
            color: #ffffff;
            box-shadow: 
                6px 6px 14px rgba(157, 107, 255, 0.35),
                -4px -4px 10px rgba(255, 255, 255, 0.85),
                inset 0 2px 3px rgba(255, 255, 255, 0.5);
            transition: all 0.2s cubic-bezier(0.34, 1.56, 0.64, 1);
        }
        .btn-clay-lavender:hover {
            transform: translateY(-2px) scale(1.02);
            box-shadow: 
                8px 10px 18px rgba(157, 107, 255, 0.42),
                -4px -4px 10px rgba(255, 255, 255, 0.9);
        }
        .btn-clay-lavender:active {
            transform: translateY(1px) scale(0.97);
            box-shadow: 
                inset 4px 4px 8px rgba(114, 68, 204, 0.45),
                inset -3px -3px 6px rgba(205, 180, 255, 0.5);
        }

        .btn-icon-neu {
            background: linear-gradient(145deg, #ffffff, #efeef4);
            box-shadow: 
                4px 4px 10px rgba(205, 195, 215, 0.45),
                -4px -4px 10px rgba(255, 255, 255, 0.9);
            transition: all 0.2s ease;
        }
        .btn-icon-neu:hover {
            transform: scale(1.06);
        }
        .btn-icon-neu:active {
            transform: scale(0.94);
            box-shadow: inset 3px 3px 6px rgba(205, 195, 215, 0.5);
        }

        /* Reveal Pill Cards (Step 3) */
        .reveal-pill {
            transition: all 0.45s cubic-bezier(0.34, 1.56, 0.64, 1);
            cursor: pointer;
        }
        .reveal-pill:hover {
            transform: translateY(-2px) scale(1.015);
        }
        .reveal-pill:active {
            transform: scale(0.98);
        }
        .pill-peach {
            background: linear-gradient(135deg, #ffe0cc 0%, #ffccb0 100%);
            box-shadow: 
                6px 6px 14px rgba(235, 175, 140, 0.32),
                -4px -4px 10px rgba(255, 255, 255, 0.85),
                inset 0 2px 3px rgba(255, 255, 255, 0.7);
        }
        .pill-pink {
            background: linear-gradient(135deg, #ffd1e3 0%, #ffb3d1 100%);
            box-shadow: 
                6px 6px 14px rgba(235, 150, 185, 0.32),
                -4px -4px 10px rgba(255, 255, 255, 0.85),
                inset 0 2px 3px rgba(255, 255, 255, 0.7);
        }
        .pill-lavender {
            background: linear-gradient(135deg, #e5d4ff 0%, #d2b5ff 100%);
            box-shadow: 
                6px 6px 14px rgba(185, 150, 235, 0.32),
                -4px -4px 10px rgba(255, 255, 255, 0.85),
                inset 0 2px 3px rgba(255, 255, 255, 0.7);
        }

        /* Screen Transitions */
        .screen-pane {
            transition: opacity 0.4s ease, transform 0.45s cubic-bezier(0.22, 1, 0.36, 1);
        }
        .screen-hidden {
            opacity: 0;
            transform: translateY(16px) scale(0.97);
            pointer-events: none;
            position: absolute;
            inset: 0;
        }
        .screen-active {
            opacity: 1;
            transform: translateY(0) scale(1);
            position: relative;
        }

        /* Cute Character & Floating Animations */
        @keyframes floatSlow {
            0%, 100% { transform: translateY(0px) rotate(0deg); }
            50% { transform: translateY(-7px) rotate(2deg); }
        }
        @keyframes floatHeart {
            0%, 100% { transform: translateY(0px) scale(1); }
            50% { transform: translateY(-10px) scale(1.08); }
        }
        @keyframes blinkEyes {
            0%, 92%, 100% { transform: scaleY(1); }
            96% { transform: scaleY(0.1); }
        }
        @keyframes tearDrop {
            0% { transform: translateY(0) scale(0.8); opacity: 0; }
            30% { opacity: 0.9; }
            80% { transform: translateY(10px) scale(1); opacity: 0.8; }
            100% { transform: translateY(14px) scale(0.7); opacity: 0; }
        }
        @keyframes heartbeat {
            0%, 100% { transform: scale(1); }
            25% { transform: scale(1.14); }
            45% { transform: scale(0.98); }
            65% { transform: scale(1.1); }
        }
        @keyframes gentleShake {
            0%, 100% { transform: translateX(0); }
            20% { transform: translateX(-6px); }
            40% { transform: translateX(6px); }
            60% { transform: translateX(-4px); }
            80% { transform: translateX(4px); }
        }
        @keyframes bgHeartDrift {
            0% { transform: translateY(0) rotate(0deg); }
            50% { transform: translateY(-20px) rotate(8deg); }
            100% { transform: translateY(0) rotate(0deg); }
        }

        .anim-float { animation: floatSlow 3.4s ease-in-out infinite; }
        .anim-heart { animation: floatHeart 2.8s ease-in-out infinite; }
        .anim-heart-delay { animation: floatHeart 3.2s ease-in-out 1.1s infinite; }
        .anim-blink { transform-origin: center; animation: blinkEyes 4s infinite; }
        .anim-tear { animation: tearDrop 2.4s ease-in infinite; }
        .anim-heartbeat { transform-origin: center; animation: heartbeat 1.8s ease-in-out infinite; }
        .anim-shake { animation: gentleShake 0.45s ease-in-out; }
        .bg-drift { animation: bgHeartDrift 7s ease-in-out infinite; }

        /* Expandable Final Letter Overlay */
        .letter-card {
            transition: all 0.55s cubic-bezier(0.34, 1.35, 0.64, 1);
        }
        .letter-expanded {
            position: absolute;
            inset: 14px;
            z-index: 30;
            border-radius: 26px;
            box-shadow: 
                0 15px 35px rgba(215, 165, 195, 0.35),
                inset 0 2px 6px rgba(255, 255, 255, 0.95);
        }

        /* Custom subtle scrollbar for long letters */
        .custom-scroll::-webkit-scrollbar {
            width: 5px;
        }
        .custom-scroll::-webkit-scrollbar-track {
            background: rgba(255, 235, 243, 0.4);
            border-radius: 10px;
        }
        .custom-scroll::-webkit-scrollbar-thumb {
            background: rgba(244, 162, 193, 0.7);
            border-radius: 10px;
        }
    </style>
</head>
<body class="flex items-center justify-center min-h-screen p-4 sm:p-6 relative">

    <!-- Dreamy Background Floating Blurred Heart Outlines -->
    <div class="fixed inset-0 pointer-events-none overflow-hidden z-0" aria-hidden="true">
        <svg class="absolute top-8 left-8 w-28 h-28 text-pink-300/40 blur-[2px] bg-drift" viewBox="0 0 100 100" fill="none" stroke="currentColor" stroke-width="3">
            <path d="M50 85 C20 62, 8 42, 22 24 C32 12, 46 18, 50 28 C54 18, 68 12, 78 24 C92 42, 80 62, 50 85 Z"/>
        </svg>
        <svg class="absolute bottom-12 right-10 w-36 h-36 text-purple-300/40 blur-[3px] bg-drift" style="animation-delay: -2.5s;" viewBox="0 0 100 100" fill="none" stroke="currentColor" stroke-width="2.5">
            <path d="M50 85 C20 62, 8 42, 22 24 C32 12, 46 18, 50 28 C54 18, 68 12, 78 24 C92 42, 80 62, 50 85 Z"/>
        </svg>
        <svg class="absolute top-1/3 right-12 w-20 h-20 text-rose-200/50 blur-[1px] bg-drift" style="animation-delay: -4s;" viewBox="0 0 100 100" fill="none" stroke="currentColor" stroke-width="3">
            <path d="M50 85 C20 62, 8 42, 22 24 C32 12, 46 18, 50 28 C54 18, 68 12, 78 24 C92 42, 80 62, 50 85 Z"/>
        </svg>
        <svg class="absolute bottom-1/4 left-12 w-24 h-24 text-amber-200/50 blur-[2px] bg-drift" style="animation-delay: -1.5s;" viewBox="0 0 100 100" fill="none" stroke="currentColor" stroke-width="3">
            <path d="M50 85 C20 62, 8 42, 22 24 C32 12, 46 18, 50 28 C54 18, 68 12, 78 24 C92 42, 80 62, 50 85 Z"/>
        </svg>
    </div>

    <!-- Main Mobile-First Neumorphic Card Frame -->
    <main class="neu-card relative z-10 w-full max-w-[390px] min-h-[610px] p-6 flex flex-col justify-between overflow-hidden">
        
        <!-- Top Utility Bar: Progress Dots, Sound Toggle & Customize Pencil Button -->
        <header class="flex items-center justify-between mb-3 z-20">
            <!-- Step Progress Indicator Dots -->
            <div class="flex items-center gap-1.5" id="stepDots" aria-label="Progress">
                <span class="w-5 h-2 rounded-full bg-pink-400 transition-all duration-300" data-dot="1"></span>
                <span class="w-2 h-2 rounded-full bg-pink-200 transition-all duration-300" data-dot="2"></span>
                <span class="w-2 h-2 rounded-full bg-pink-200 transition-all duration-300" data-dot="3"></span>
                <span class="w-2 h-2 rounded-full bg-pink-200 transition-all duration-300" data-dot="4"></span>
            </div>

            <!-- Action Controls: Audio Toggle & Personalize Modal Trigger -->
            <div class="flex items-center gap-2">
                <button id="soundToggleBtn" type="button" title="Toggle gentle chimes" aria-label="Toggle sound effects" class="btn-icon-neu w-9 h-9 rounded-full flex items-center justify-center text-pink-500">
                    <!-- Sound On SVG -->
                    <svg id="iconSoundOn" class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                        <polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"></polygon>
                        <path d="M15.54 8.46a5 5 0 0 1 0 7.07"></path>
                        <path d="M19.07 4.93a10 10 0 0 1 0 14.14"></path>
                    </svg>
                    <!-- Sound Off SVG -->
                    <svg id="iconSoundOff" class="w-4 h-4 hidden text-gray-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                        <polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"></polygon>
                        <line x1="23" y1="9" x2="17" y2="15"></line>
                        <line x1="17" y1="9" x2="23" y2="15"></line>
                    </svg>
                </button>

                <button id="openCustomizeBtn" type="button" title="Customize messages" aria-label="Customize card" class="btn-icon-neu px-3 h-9 rounded-full flex items-center gap-1.5 text-xs font-semibold text-gray-600 hover:text-pink-500">
                    <svg class="w-3.5 h-3.5 text-pink-500" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.3" stroke-linecap="round" stroke-linejoin="round">
                        <path d="M12 20h9"></path>
                        <path d="M16.5 3.5a2.121 2.121 0 0 1 3 3L7 19l-4 1 1-4L16.5 3.5z"></path>
                    </svg>
                    <span>Edit</span>
                </button>
            </div>
        </header>

        <!-- SCREENS CONTAINER -->
        <div class="relative flex-1 flex flex-col justify-between">

            <!-- ================= SCREEN 1: HEY CUTIEPIE ================= -->
            <section id="screen-1" class="screen-pane screen-active flex-1 flex flex-col justify-between items-center text-center">
                <!-- Recessed Soft Pink Illustration Box -->
                <div id="gif-box-s1" class="neu-inset-pink w-full h-64 rounded-[26px] relative overflow-hidden flex items-center justify-center p-4">
                    <!-- Custom GIF Image (defaults to P.gif; falls back to SVG if not found) -->
                    <img id="gif-img-s1" src="P.gif" alt="Screen 1 custom GIF" class="w-full h-full object-contain rounded-[20px] z-10" onerror="handleGifError('s1')" />

                    <!-- Floating Hearts & Cherry Blossoms (fallback SVG illustration) -->
                    <svg id="svg-s1" class="w-full h-full hidden" viewBox="0 0 300 220" fill="none">
                        <!-- Soft sparkles -->
                        <circle cx="48" cy="42" r="3" fill="#ffffff" opacity="0.8"/>
                        <circle cx="255" cy="55" r="2.5" fill="#ffffff" opacity="0.85"/>
                        <circle cx="235" cy="175" r="3.5" fill="#ffffff" opacity="0.7"/>

                        <!-- Floating Pink Hearts -->
                        <g class="anim-heart">
                            <path d="M55 75 C43 66, 38 58, 44 51 C48 46, 53 48, 55 52 C57 48, 62 46, 66 51 C72 58, 67 66, 55 75 Z" fill="#ff7aa2"/>
                        </g>
                        <g class="anim-heart-delay">
                            <path d="M245 92 C236 85, 232 78, 237 73 C240 69, 244 71, 245 74 C246 71, 250 69, 253 73 C258 78, 254 85, 245 92 Z" fill="#ff9ebb"/>
                        </g>

                        <!-- Cherry Blossom Accents -->
                        <g transform="translate(232, 34) scale(0.85)" class="anim-float">
                            <circle cx="0" cy="-9" r="6" fill="#fff0f5"/>
                            <circle cx="8.5" cy="-3" r="6" fill="#fff0f5"/>
                            <circle cx="5.5" cy="7.5" r="6" fill="#fff0f5"/>
                            <circle cx="-5.5" cy="7.5" r="6" fill="#fff0f5"/>
                            <circle cx="-8.5" cy="-3" r="6" fill="#fff0f5"/>
                            <circle cx="0" cy="0" r="3.5" fill="#ffb3c6"/>
                        </g>
                        <g transform="translate(56, 165) scale(0.75)" class="anim-float">
                            <circle cx="0" cy="-9" r="6" fill="#fff0f5"/>
                            <circle cx="8.5" cy="-3" r="6" fill="#fff0f5"/>
                            <circle cx="5.5" cy="7.5" r="6" fill="#fff0f5"/>
                            <circle cx="-5.5" cy="7.5" r="6" fill="#fff0f5"/>
                            <circle cx="-8.5" cy="-3" r="6" fill="#fff0f5"/>
                            <circle cx="0" cy="0" r="3.5" fill="#ffb3c6"/>
                        </g>

                        <!-- Kawaii Chubby White Bunny (Mochi / Peach Style) -->
                        <g class="anim-float" transform="translate(150, 125)">
                            <!-- Shadow underneath -->
                            <ellipse cx="0" cy="68" rx="46" ry="9" fill="#e8aec5" opacity="0.45"/>

                            <!-- Bunny Left Ear -->
                            <g transform="rotate(-12 -18 -45)">
                                <rect x="-28" y="-88" width="20" height="52" rx="10" fill="#ffffff" stroke="#f0dce4" stroke-width="2"/>
                                <rect x="-23" y="-80" width="10" height="36" rx="5" fill="#ffc2d6"/>
                            </g>
                            <!-- Bunny Right Ear -->
                            <g transform="rotate(12 18 -45)">
                                <rect x="8" y="-88" width="20" height="52" rx="10" fill="#ffffff" stroke="#f0dce4" stroke-width="2"/>
                                <rect x="13" y="-80" width="10" height="36" rx="5" fill="#ffc2d6"/>
                            </g>

                            <!-- Chubby Body -->
                            <path d="M-42 22 C-46 52, -32 66, 0 66 C32 66, 46 52, 42 22 C39 2, 24 -8, 0 -8 C-24 -8, -39 2, -42 22 Z" fill="#ffffff" stroke="#f0dce4" stroke-width="2"/>

                            <!-- Chubby Head -->
                            <ellipse cx="0" cy="-14" rx="46" ry="38" fill="#ffffff" stroke="#f0dce4" stroke-width="2"/>

                            <!-- Rosy Cheeks -->
                            <ellipse cx="-26" cy="-7" rx="9" ry="5.5" fill="#ff9ebb" opacity="0.65"/>
                            <ellipse cx="26" cy="-7" rx="9" ry="5.5" fill="#ff9ebb" opacity="0.65"/>

                            <!-- Blinking Cute Eyes -->
                            <g class="anim-blink">
                                <circle cx="-17" cy="-15" r="4.2" fill="#4a3b42"/>
                                <circle cx="-18.3" cy="-16.5" r="1.4" fill="#ffffff"/>
                                <circle cx="17" cy="-15" r="4.2" fill="#4a3b42"/>
                                <circle cx="15.7" cy="-16.5" r="1.4" fill="#ffffff"/>
                            </g>

                            <!-- Tiny Bunny Nose & W-Mouth -->
                            <path d="M-3 -10 Q0 -13 3 -10 Q0 -7 -3 -10 Z" fill="#ff85a8"/>
                            <path d="M-6 -6 Q-3 -2 0 -6 Q3 -2 6 -6" stroke="#5c4952" stroke-width="2" stroke-linecap="round" fill="none"/>

                            <!-- Little Paws Holding a Mini Heart -->
                            <ellipse cx="-16" cy="24" rx="10" ry="8" fill="#ffffff" stroke="#f0dce4" stroke-width="1.8"/>
                            <ellipse cx="16" cy="24" rx="10" ry="8" fill="#ffffff" stroke="#f0dce4" stroke-width="1.8"/>
                            <path d="M0 34 C-12 25, -16 17, -10 11 C-6 7, -1 9, 0 13 C1 9, 6 7, 10 11 C16 17, 12 25, 0 34 Z" fill="#ff6b95" class="anim-heartbeat"/>
                        </g>
                    </svg>

                    <!-- Quick GIF Trigger Badge on Screen 1 -->
                    <button type="button" onclick="event.stopPropagation(); openCustomizeToSlot('input-gif-s1');" title="Set GIF for Screen 1" class="z-20 absolute bottom-2.5 right-2.5 bg-white/85 hover:bg-white text-pink-600 text-[11px] font-bold px-2.5 py-1 rounded-full shadow-sm border border-pink-100 transition">
                        + GIF
                    </button>
                </div>

                <!-- Text Content -->
                <div class="my-4 px-2">
                    <h1 id="display-s1-title" class="font-cursive text-[40px] leading-tight text-gray-800 font-bold mb-2">
                        Hey Cutiepie
                    </h1>
                    <p id="display-s1-sub" class="text-[15px] leading-relaxed text-gray-600 font-medium">
                        Can we talk for a moment? There's something important I want to tell you.
                    </p>
                </div>

                <!-- Primary Action Pill Button -->
                <button type="button" onclick="goToScreen(2)" class="btn-clay-pink w-full py-3.5 px-6 rounded-full font-bold text-[16px] tracking-wide flex items-center justify-center gap-2">
                    <span>Continue</span>
                    <span class="text-lg leading-none">♥</span>
                </button>
            </section>


            <!-- ================= SCREEN 2: SAD / APOLOGETIC KITTEN ================= -->
            <section id="screen-2" class="screen-pane screen-hidden flex-1 flex flex-col justify-between items-center text-center">
                <!-- Recessed Soft Lavender Illustration Box -->
                <div id="gif-box-s2" class="neu-inset-lavender w-full h-64 rounded-[26px] relative overflow-hidden flex items-center justify-center p-4">
                    <!-- Custom GIF Image (defaults to Q.gif; falls back to SVG if not found) -->
                    <img id="gif-img-s2" src="Q.gif" alt="Screen 2 custom GIF" class="w-full h-full object-contain rounded-[20px] z-10" onerror="handleGifError('s2')" />

                    <svg id="svg-s2" class="w-full h-full hidden" viewBox="0 0 300 220" fill="none">
                        <!-- Floating Purple / Lavender Hearts -->
                        <g class="anim-heart">
                            <path d="M52 72 C41 64, 37 56, 42 50 C46 46, 50 48, 52 51 C54 48, 58 46, 62 50 C67 56, 63 64, 52 72 Z" fill="#a879ff"/>
                        </g>
                        <g class="anim-heart-delay">
                            <path d="M248 84 C239 77, 235 70, 240 65 C243 61, 247 63, 248 66 C249 63, 253 61, 256 65 C261 70, 257 77, 248 84 Z" fill="#c39eff"/>
                        </g>
                        <g class="anim-heart" style="animation-delay: 0.6s;">
                            <path d="M72 158 C65 153, 62 148, 66 144 C68 141, 71 143, 72 145 C73 143, 76 141, 78 144 C82 148, 79 153, 72 158 Z" fill="#b892ff"/>
                        </g>

                        <!-- Sad Apologetic White Kitten Holding Cheeks -->
                        <g class="anim-float" transform="translate(150, 124)">
                            <!-- Shadow -->
                            <ellipse cx="0" cy="68" rx="46" ry="9" fill="#cbb6eb" opacity="0.45"/>

                            <!-- Kitten Left Ear -->
                            <path d="M-38 -32 L-32 -66 L-10 -46 Z" fill="#ffffff" stroke="#e4d8f5" stroke-width="2" stroke-linejoin="round"/>
                            <path d="M-33 -37 L-29 -58 L-15 -45 Z" fill="#e5c7ff"/>

                            <!-- Kitten Right Ear -->
                            <path d="M38 -32 L32 -66 L10 -46 Z" fill="#ffffff" stroke="#e4d8f5" stroke-width="2" stroke-linejoin="round"/>
                            <path d="M33 -37 L29 -58 L15 -45 Z" fill="#e5c7ff"/>

                            <!-- Kitten Chubby Body -->
                            <path d="M-40 22 C-44 52, -30 66, 0 66 C30 66, 44 52, 40 22 C37 2, 22 -8, 0 -8 C-22 -8, -37 2, -40 22 Z" fill="#ffffff" stroke="#e4d8f5" stroke-width="2"/>

                            <!-- Kitten Head -->
                            <ellipse cx="0" cy="-14" rx="45" ry="37" fill="#ffffff" stroke="#e4d8f5" stroke-width="2"/>

                            <!-- Sad Slanted Eyebrows -->
                            <path d="M-24 -25 L-12 -28" stroke="#6d5d7a" stroke-width="2.2" stroke-linecap="round"/>
                            <path d="M24 -25 L12 -28" stroke="#6d5d7a" stroke-width="2.2" stroke-linecap="round"/>

                            <!-- Big Teary Puppy/Kitten Eyes -->
                            <g>
                                <circle cx="-17" cy="-15" r="5.5" fill="#4a3f54"/>
                                <circle cx="-19" cy="-17" r="2" fill="#ffffff"/>
                                <circle cx="-15" cy="-13" r="1" fill="#ffffff"/>

                                <circle cx="17" cy="-15" r="5.5" fill="#4a3f54"/>
                                <circle cx="15" cy="-17" r="2" fill="#ffffff"/>
                                <circle cx="19" cy="-13" r="1" fill="#ffffff"/>
                            </g>

                            <!-- Animated Teardrops -->
                            <path d="M-23 -9 C-23 -9, -26 -3, -23 -1 C-20 -3, -23 -9, -23 -9 Z" fill="#89c4ff" class="anim-tear"/>
                            <path d="M23 -9 C23 -9, 26 -3, 23 -1 C20 -3, 23 -9, 23 -9 Z" fill="#89c4ff" class="anim-tear" style="animation-delay: 1.2s;"/>

                            <!-- Rosy Sad Cheeks -->
                            <ellipse cx="-27" cy="-6" rx="8.5" ry="5" fill="#ffb3d1" opacity="0.6"/>
                            <ellipse cx="27" cy="-6" rx="8.5" ry="5" fill="#ffb3d1" opacity="0.6"/>

                            <!-- Wavy Apologetic Mouth -->
                            <path d="M-8 -3 Q-4 -7 0 -4 Q4 -7 8 -3" stroke="#6d5d7a" stroke-width="2" stroke-linecap="round" fill="none"/>

                            <!-- Paws Held Up to Cheeks ("Oh no, I'm sorry") -->
                            <ellipse cx="-28" cy="6" rx="11" ry="13" transform="rotate(-18 -28 6)" fill="#ffffff" stroke="#e4d8f5" stroke-width="2"/>
                            <ellipse cx="28" cy="6" rx="11" ry="13" transform="rotate(18 28 6)" fill="#ffffff" stroke="#e4d8f5" stroke-width="2"/>
                        </g>
                    </svg>

                    <!-- Quick GIF Trigger Badge on Screen 2 -->
                    <button type="button" onclick="event.stopPropagation(); openCustomizeToSlot('input-gif-s2');" title="Set GIF for Screen 2" class="z-20 absolute bottom-2.5 right-2.5 bg-white/85 hover:bg-white text-purple-600 text-[11px] font-bold px-2.5 py-1 rounded-full shadow-sm border border-purple-100 transition">
                        + GIF
                    </button>
                </div>

                <!-- Apology Subtext -->
                <div class="my-5 px-3">
                    <p id="display-s2-sub" class="text-[17px] leading-relaxed text-gray-700 font-semibold">
                        I know I hurt you... and I've been feeling bad about it.
                    </p>
                </div>

                <!-- Bottom Navigation Row -->
                <div class="w-full flex items-center gap-3">
                    <button type="button" onclick="goToScreen(1)" aria-label="Go back" class="btn-icon-neu w-12 h-12 rounded-full flex items-center justify-center text-gray-500 shrink-0">
                        ←
                    </button>
                    <button type="button" onclick="goToScreen(3)" class="btn-clay-lavender flex-1 py-3.5 px-6 rounded-full font-bold text-[16px] tracking-wide flex items-center justify-center gap-2">
                        <span>Next</span>
                        <span>→</span>
                    </button>
                </div>
            </section>


            <!-- ================= SCREEN 3: THREE INTERACTIVE REVEAL PILLS ================= -->
            <section id="screen-3" class="screen-pane screen-hidden flex-1 flex flex-col justify-between items-center text-center">
                <!-- Header -->
                <div class="mt-1">
                    <h2 id="display-s3-title" class="font-cursive text-[33px] leading-tight text-gray-800 font-bold">
                        Little things I want to tell you...
                    </h2>
                    <p class="text-xs uppercase tracking-widest text-pink-400 font-bold mt-1" id="tapHintText">
                        Tap each one ✨
                    </p>
                </div>

                <!-- Three Stacked Pill-Shaped Interactive Reveal Cards -->
                <div class="w-full flex flex-col gap-3.5 my-3" id="pillsContainer">
                    
                    <!-- Card 1: Soft Peach Gradient -->
                    <div onclick="revealPill(0)" id="pill-0" role="button" tabindex="0" class="reveal-pill pill-peach w-full min-h-[76px] rounded-[24px] px-5 py-3.5 flex items-center justify-center relative overflow-hidden">
                        <!-- Initial Heart State -->
                        <div class="pill-front flex items-center gap-2.5 transition-all duration-300">
                            <div class="w-10 h-10 rounded-full bg-white/75 flex items-center justify-center shadow-sm anim-heartbeat">
                                <svg class="w-5 h-5 text-orange-400" viewBox="0 0 24 24" fill="currentColor">
                                    <path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/>
                                </svg>
                            </div>
                            <span class="text-sm font-bold text-orange-900/60">Tap to open</span>
                        </div>
                        <!-- Revealed Message State -->
                        <div class="pill-back hidden opacity-0 transition-all duration-300 text-[14.5px] font-bold text-orange-950 leading-snug">
                            <span id="display-pill-1">I messed up... and I'm really sorry for that.</span>
                        </div>
                    </div>

                    <!-- Card 2: Soft Pink Gradient -->
                    <div onclick="revealPill(1)" id="pill-1" role="button" tabindex="0" class="reveal-pill pill-pink w-full min-h-[76px] rounded-[24px] px-5 py-3.5 flex items-center justify-center relative overflow-hidden">
                        <div class="pill-front flex items-center gap-2.5 transition-all duration-300">
                            <div class="w-10 h-10 rounded-full bg-white/75 flex items-center justify-center shadow-sm anim-heartbeat" style="animation-delay: 0.3s;">
                                <svg class="w-5 h-5 text-pink-500" viewBox="0 0 24 24" fill="currentColor">
                                    <path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/>
                                </svg>
                            </div>
                            <span class="text-sm font-bold text-pink-900/60">Tap to open</span>
                        </div>
                        <div class="pill-back hidden opacity-0 transition-all duration-300 text-[14.5px] font-bold text-pink-950 leading-snug">
                            <span id="display-pill-2">I promise I'll be better for you.</span>
                        </div>
                    </div>

                    <!-- Card 3: Soft Lavender Gradient -->
                    <div onclick="revealPill(2)" id="pill-2" role="button" tabindex="0" class="reveal-pill pill-lavender w-full min-h-[76px] rounded-[24px] px-5 py-3.5 flex items-center justify-center relative overflow-hidden">
                        <div class="pill-front flex items-center gap-2.5 transition-all duration-300">
                            <div class="w-10 h-10 rounded-full bg-white/75 flex items-center justify-center shadow-sm anim-heartbeat" style="animation-delay: 0.6s;">
                                <svg class="w-5 h-5 text-purple-500" viewBox="0 0 24 24" fill="currentColor">
                                    <path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/>
                                </svg>
                            </div>
                            <span class="text-sm font-bold text-purple-900/60">Tap to open</span>
                        </div>
                        <div class="pill-back hidden opacity-0 transition-all duration-300 text-[14.5px] font-bold text-purple-950 leading-snug">
                            <span id="display-pill-3">Please forgive me... You mean so much to me.</span>
                        </div>
                    </div>

                </div>

                <!-- Bottom Navigation Row -->
                <div class="w-full flex items-center gap-3">
                    <button type="button" onclick="goToScreen(2)" aria-label="Go back" class="btn-icon-neu w-12 h-12 rounded-full flex items-center justify-center text-gray-500 shrink-0">
                        ←
                    </button>
                    <button id="myMessageBtn" type="button" onclick="handleStep3Next()" class="btn-clay-pink opacity-80 flex-1 py-3.5 px-6 rounded-full font-bold text-[16px] tracking-wide flex items-center justify-center gap-2 transition-all">
                        <span>My message</span>
                        <span>→</span>
                    </button>
                </div>
            </section>


            <!-- ================= SCREEN 4: FROM MY HEART & EXPANDABLE LETTER ================= -->
            <section id="screen-4" class="screen-pane screen-hidden flex-1 flex flex-col justify-between items-center text-center">
                <!-- Top Heading -->
                <div class="w-full flex items-center justify-between px-1">
                    <button type="button" onclick="goToScreen(3)" aria-label="Go back" class="btn-icon-neu w-8 h-8 rounded-full flex items-center justify-center text-xs text-gray-500">
                        ←
                    </button>
                    <h2 id="display-s4-title" class="font-cursive text-[34px] leading-tight text-gray-800 font-bold">
                        From my heart...
                    </h2>
                    <button type="button" onclick="resetExperience()" title="Replay from beginning" aria-label="Replay" class="btn-icon-neu w-8 h-8 rounded-full flex items-center justify-center text-xs text-pink-500">
                        ↻
                    </button>
                </div>

                <!-- Top Row: Two Side-by-Side Rounded Square Kitten Windows -->
                <div class="grid grid-cols-2 gap-3.5 w-full my-2.5">
                    <!-- Left Kitten Holding Red Heart -->
                    <div id="gif-box-s4-left" onclick="openCustomizeToSlot('input-gif-s4-left')" title="Tap to set left GIF" class="neu-inset-pink aspect-square rounded-[24px] p-2 flex items-center justify-center overflow-hidden relative cursor-pointer group">
                        <img id="gif-img-s4-left" src="" alt="Screen 4 left custom GIF" class="hidden w-full h-full object-cover rounded-[18px] z-10" onerror="handleGifError('s4-left')" />
                        <svg id="svg-s4-left" class="w-full h-full" viewBox="0 0 140 140" fill="none">
                            <g class="anim-float" transform="translate(70, 78)">
                                <ellipse cx="0" cy="42" rx="28" ry="5" fill="#e8aec5" opacity="0.4"/>
                                <!-- Ears -->
                                <path d="M-24 -20 L-20 -44 L-6 -30 Z" fill="#ffffff" stroke="#f0dce4" stroke-width="1.8" stroke-linejoin="round"/>
                                <path d="M24 -20 L20 -44 L6 -30 Z" fill="#ffffff" stroke="#f0dce4" stroke-width="1.8" stroke-linejoin="round"/>
                                <!-- Body & Head -->
                                <ellipse cx="0" cy="18" rx="26" ry="24" fill="#ffffff" stroke="#f0dce4" stroke-width="1.8"/>
                                <ellipse cx="0" cy="-10" rx="29" ry="24" fill="#ffffff" stroke="#f0dce4" stroke-width="1.8"/>
                                <!-- Happy Closed Eyes -->
                                <path d="M-15 -11 Q-11 -16 -7 -11" stroke="#4a3b42" stroke-width="2" stroke-linecap="round" fill="none"/>
                                <path d="M7 -11 Q11 -16 15 -11" stroke="#4a3b42" stroke-width="2" stroke-linecap="round" fill="none"/>
                                <!-- Cheeks -->
                                <ellipse cx="-18" cy="-5" rx="5.5" ry="3.2" fill="#ff9ebb" opacity="0.7"/>
                                <ellipse cx="18" cy="-5" rx="5.5" ry="3.2" fill="#ff9ebb" opacity="0.7"/>
                                <!-- Mouth -->
                                <path d="M-4 -4 Q0 0 4 -4" stroke="#5c4952" stroke-width="1.8" stroke-linecap="round" fill="none"/>
                                <!-- Big Red Heart Held -->
                                <path d="M0 32 C-16 20, -22 10, -14 2 C-9 -3, -2 0, 0 5 C2 0, 9 -3, 14 2 C22 10, 16 20, 0 32 Z" fill="#ff4d6d" class="anim-heartbeat"/>
                            </g>
                        </svg>
                        <span class="z-20 opacity-0 group-hover:opacity-100 transition-opacity absolute bottom-1.5 right-1.5 bg-white/90 text-pink-600 text-[10px] font-bold px-2 py-0.5 rounded-full shadow-sm">
                            GIF
                        </span>
                    </div>

                    <!-- Right Kitten Holding Red Heart -->
                    <div id="gif-box-s4-right" onclick="openCustomizeToSlot('input-gif-s4-right')" title="Tap to set right GIF" class="neu-inset-lavender aspect-square rounded-[24px] p-2 flex items-center justify-center overflow-hidden relative cursor-pointer group">
                        <img id="gif-img-s4-right" src="" alt="Screen 4 right custom GIF" class="hidden w-full h-full object-cover rounded-[18px] z-10" onerror="handleGifError('s4-right')" />
                        <svg id="svg-s4-right" class="w-full h-full" viewBox="0 0 140 140" fill="none">
                            <g class="anim-float" style="animation-delay: 0.7s;" transform="translate(70, 78)">
                                <ellipse cx="0" cy="42" rx="28" ry="5" fill="#cbb6eb" opacity="0.4"/>
                                <!-- Ears -->
                                <path d="M-24 -20 L-20 -44 L-6 -30 Z" fill="#ffffff" stroke="#e4d8f5" stroke-width="1.8" stroke-linejoin="round"/>
                                <path d="M24 -20 L20 -44 L6 -30 Z" fill="#ffffff" stroke="#e4d8f5" stroke-width="1.8" stroke-linejoin="round"/>
                                <!-- Body & Head -->
                                <ellipse cx="0" cy="18" rx="26" ry="24" fill="#ffffff" stroke="#e4d8f5" stroke-width="1.8"/>
                                <ellipse cx="0" cy="-10" rx="29" ry="24" fill="#ffffff" stroke="#e4d8f5" stroke-width="1.8"/>
                                <!-- Sweet Sparkly Eyes -->
                                <g class="anim-blink">
                                    <circle cx="-11" cy="-11" r="3" fill="#4a3f54"/>
                                    <circle cx="-12" cy="-12" r="1" fill="#ffffff"/>
                                    <circle cx="11" cy="-11" r="3" fill="#4a3f54"/>
                                    <circle cx="10" cy="-12" r="1" fill="#ffffff"/>
                                </g>
                                <!-- Cheeks -->
                                <ellipse cx="-18" cy="-5" rx="5.5" ry="3.2" fill="#ffb3d1" opacity="0.7"/>
                                <ellipse cx="18" cy="-5" rx="5.5" ry="3.2" fill="#ffb3d1" opacity="0.7"/>
                                <!-- Mouth -->
                                <path d="M-4 -4 Q0 0 4 -4" stroke="#6d5d7a" stroke-width="1.8" stroke-linecap="round" fill="none"/>
                                <!-- Big Red Heart Held -->
                                <path d="M0 32 C-16 20, -22 10, -14 2 C-9 -3, -2 0, 0 5 C2 0, 9 -3, 14 2 C22 10, 16 20, 0 32 Z" fill="#ff4d6d" class="anim-heartbeat" style="animation-delay: 0.4s;"/>
                            </g>
                        </svg>
                        <span class="z-20 opacity-0 group-hover:opacity-100 transition-opacity absolute bottom-1.5 right-1.5 bg-white/90 text-purple-600 text-[10px] font-bold px-2 py-0.5 rounded-full shadow-sm">
                            GIF
                        </span>
                    </div>
                </div>

                <!-- Bottom Expandable Floral "I'm Sorry" Card -->
                <div id="finalLetterBox" onclick="toggleLetterExpand()" role="button" tabindex="0" class="letter-card neu-inset-cream w-full flex-1 min-h-[215px] rounded-[26px] p-5 relative overflow-hidden flex flex-col items-center justify-center cursor-pointer border border-pink-100/80">
                    
                    <!-- Watercolor-style Floral Corner Accents (Top-Left & Bottom-Right) -->
                    <svg class="absolute top-0 left-0 w-24 h-24 pointer-events-none opacity-85" viewBox="0 0 100 100" fill="none">
                        <circle cx="18" cy="22" r="16" fill="#ffd6e7" opacity="0.6"/>
                        <circle cx="36" cy="14" r="12" fill="#e5d4ff" opacity="0.6"/>
                        <circle cx="14" cy="40" r="11" fill="#ffe5d4" opacity="0.6"/>
                        <!-- Delicate Leaf & Petals -->
                        <path d="M8 55 Q22 38 42 35 Q28 52 8 55 Z" fill="#b7e4c7" opacity="0.75"/>
                        <path d="M35 8 Q42 24 58 28 Q42 32 35 8 Z" fill="#b7e4c7" opacity="0.75"/>
                        <circle cx="22" cy="22" r="5" fill="#ff8fab"/>
                        <circle cx="22" cy="22" r="2" fill="#fff3b0"/>
                    </svg>

                    <svg class="absolute bottom-0 right-0 w-24 h-24 pointer-events-none opacity-85 rotate-180" viewBox="0 0 100 100" fill="none">
                        <circle cx="18" cy="22" r="16" fill="#ffd6e7" opacity="0.6"/>
                        <circle cx="36" cy="14" r="12" fill="#e5d4ff" opacity="0.6"/>
                        <circle cx="14" cy="40" r="11" fill="#ffe5d4" opacity="0.6"/>
                        <path d="M8 55 Q22 38 42 35 Q28 52 8 55 Z" fill="#b7e4c7" opacity="0.75"/>
                        <path d="M35 8 Q42 24 58 28 Q42 32 35 8 Z" fill="#b7e4c7" opacity="0.75"/>
                        <circle cx="22" cy="22" r="5" fill="#ff8fab"/>
                        <circle cx="22" cy="22" r="2" fill="#fff3b0"/>
                    </svg>

                    <!-- Collapsed Preview View -->
                    <div id="letterCollapsedView" class="flex flex-col items-center justify-center z-10 transition-opacity duration-300">
                        <span class="text-xs font-bold tracking-wider text-pink-500 uppercase bg-pink-50 px-3 py-1 rounded-full shadow-sm mb-2 animate-bounce">
                            ↓ Tap to see message ↓
                        </span>
                        <h3 id="display-s4-card-title" class="font-cursive text-[46px] leading-none text-gray-800 font-bold mt-1">
                            I'm Sorry
                        </h3>
                    </div>

                    <!-- Expanded Full Letter View -->
                    <div id="letterExpandedView" class="hidden flex-col h-full w-full z-10 text-left pt-2 pb-1 px-1">
                        <div class="flex items-center justify-between border-b border-pink-100 pb-2 mb-3">
                            <h3 id="display-letter-heading" class="font-cursive text-[36px] leading-none text-pink-600 font-bold">
                                I'm Sorry
                            </h3>
                            <span class="text-xs font-semibold text-gray-400 bg-white/80 px-2.5 py-1 rounded-full border border-pink-100">
                                Tap to close ✕
                            </span>
                        </div>
                        <div class="flex-1 overflow-y-auto custom-scroll pr-1">
                            <p id="display-letter-body" class="text-[14.5px] leading-[1.7] text-gray-700 font-medium whitespace-pre-line">
For hurting you and making you feel upset, I'm truly sorry. I never wanted to be the reason behind your tears or your silence. You matter to me more than I always manage to show, and I hate that I let you down. I promise to grow, to listen, and to be better for you every single day. Thank you for staying, for caring, and for being you. I'm really trying... and I hope you can forgive me.
                            </p>
                        </div>
                        <div class="mt-3 pt-2 border-t border-pink-100 flex items-center justify-between">
                            <span class="text-xs text-pink-400 font-semibold">With all my love ♥</span>
                            <button type="button" onclick="event.stopPropagation(); resetExperience();" class="text-xs font-bold text-purple-600 hover:text-purple-800 bg-purple-50 px-3 py-1.5 rounded-full transition">
                                Replay Card ↻
                            </button>
                        </div>
                    </div>

                </div>
            </section>

        </div>
    </main>


    <!-- ================= CUSTOMIZE / PERSONALIZE MODAL ================= -->
    <div id="customizeModal" class="fixed inset-0 z-50 bg-gray-900/35 backdrop-blur-sm hidden items-center justify-center p-4">
        <div class="neu-card w-full max-w-[420px] max-h-[90vh] flex flex-col p-6 overflow-hidden">
            <div class="flex items-center justify-between border-b border-gray-200/70 pb-3 mb-4">
                <div>
                    <h3 class="font-cursive text-3xl text-gray-800 font-bold">Personalize Card</h3>
                    <p class="text-xs text-gray-500">Edit any message below to make it yours</p>
                </div>
                <button id="closeCustomizeBtn" type="button" class="btn-icon-neu w-8 h-8 rounded-full flex items-center justify-center text-gray-500 font-bold">
                    ✕
                </button>
            </div>

            <!-- Scrollable Form Fields -->
            <div class="flex-1 overflow-y-auto custom-scroll space-y-3.5 pr-1 text-left">
                <div>
                    <label class="block text-xs font-bold text-gray-600 mb-1">Greeting Heading (Screen 1)</label>
                    <input id="input-s1-title" type="text" class="w-full rounded-xl border border-pink-200 bg-white/80 px-3.5 py-2 text-sm text-gray-700 focus:outline-none focus:ring-2 focus:ring-pink-300" value="Hey Cutiepie">
                </div>

                <div>
                    <label class="block text-xs font-bold text-gray-600 mb-1">Opening Subtext (Screen 1)</label>
                    <textarea id="input-s1-sub" rows="2" class="w-full rounded-xl border border-pink-200 bg-white/80 px-3.5 py-2 text-sm text-gray-700 focus:outline-none focus:ring-2 focus:ring-pink-300">Can we talk for a moment? There's something important I want to tell you.</textarea>
                </div>

                <!-- Custom GIF URLs Section -->
                <div class="grid grid-cols-1 gap-2.5 bg-purple-50/60 p-3 rounded-2xl border border-purple-100">
                    <span class="text-xs font-bold text-purple-700">Custom GIF URLs or Filenames (leave blank for cute SVG)</span>
                    <div>
                        <label class="block text-[11px] font-semibold text-gray-600 mb-0.5">Screen 1 Greeting GIF</label>
                        <input id="input-gif-s1" type="text" value="P.gif" placeholder="P.gif or https://..." class="w-full rounded-xl border border-pink-200 bg-white px-3 py-1.5 text-xs text-gray-700 focus:outline-none focus:ring-2 focus:ring-pink-300">
                    </div>
                    <div>
                        <label class="block text-[11px] font-semibold text-gray-600 mb-0.5">Screen 2 Apology GIF</label>
                        <input id="input-gif-s2" type="text" value="Q.gif" placeholder="Q.gif or https://..." class="w-full rounded-xl border border-purple-200 bg-white px-3 py-1.5 text-xs text-gray-700 focus:outline-none focus:ring-2 focus:ring-purple-300">
                    </div>
                    <div class="grid grid-cols-2 gap-2">
                        <div>
                            <label class="block text-[11px] font-semibold text-gray-600 mb-0.5">Screen 4 Left Box GIF</label>
                            <input id="input-gif-s4-left" type="text" placeholder="https://..." class="w-full rounded-xl border border-pink-200 bg-white px-2.5 py-1.5 text-xs text-gray-700 focus:outline-none focus:ring-2 focus:ring-pink-300">
                        </div>
                        <div>
                            <label class="block text-[11px] font-semibold text-gray-600 mb-0.5">Screen 4 Right Box GIF</label>
                            <input id="input-gif-s4-right" type="text" placeholder="https://..." class="w-full rounded-xl border border-purple-200 bg-white px-2.5 py-1.5 text-xs text-gray-700 focus:outline-none focus:ring-2 focus:ring-purple-300">
                        </div>
                    </div>
                </div>

                <div>
                    <label class="block text-xs font-bold text-gray-600 mb-1">Apology Subtext (Screen 2)</label>
                    <textarea id="input-s2-sub" rows="2" class="w-full rounded-xl border border-purple-200 bg-white/80 px-3.5 py-2 text-sm text-gray-700 focus:outline-none focus:ring-2 focus:ring-purple-300">I know I hurt you... and I've been feeling bad about it.</textarea>
                </div>

                <div class="grid grid-cols-1 gap-2.5 bg-pink-50/60 p-3 rounded-2xl border border-pink-100">
                    <span class="text-xs font-bold text-pink-600">3 Tap-to-Reveal Pills (Screen 3)</span>
                    <input id="input-pill-1" type="text" class="w-full rounded-xl border border-orange-200 bg-white px-3 py-1.5 text-xs text-gray-700 focus:outline-none focus:ring-2 focus:ring-orange-300" value="I messed up... and I'm really sorry for that.">
                    <input id="input-pill-2" type="text" class="w-full rounded-xl border border-pink-200 bg-white px-3 py-1.5 text-xs text-gray-700 focus:outline-none focus:ring-2 focus:ring-pink-300" value="I promise I'll be better for you.">
                    <input id="input-pill-3" type="text" class="w-full rounded-xl border border-purple-200 bg-white px-3 py-1.5 text-xs text-gray-700 focus:outline-none focus:ring-2 focus:ring-purple-300" value="Please forgive me... You mean so much to me.">
                </div>

                <div>
                    <label class="block text-xs font-bold text-gray-600 mb-1">Final Letter Heading (Screen 4)</label>
                    <input id="input-letter-heading" type="text" class="w-full rounded-xl border border-pink-200 bg-white/80 px-3.5 py-2 text-sm text-gray-700 focus:outline-none focus:ring-2 focus:ring-pink-300" value="I'm Sorry">
                </div>

                <div>
                    <label class="block text-xs font-bold text-gray-600 mb-1">Full Heartfelt Letter (Screen 4)</label>
                    <textarea id="input-letter-body" rows="5" class="w-full rounded-xl border border-pink-200 bg-white/80 px-3.5 py-2 text-sm text-gray-700 focus:outline-none focus:ring-2 focus:ring-pink-300">For hurting you and making you feel upset, I'm truly sorry. I never wanted to be the reason behind your tears or your silence. You matter to me more than I always manage to show, and I hate that I let you down. I promise to grow, to listen, and to be better for you every single day. Thank you for staying, for caring, and for being you. I'm really trying... and I hope you can forgive me.</textarea>
                </div>
            </div>

            <!-- Modal Footer Actions -->
            <div class="mt-4 pt-3 border-t border-gray-200/70 flex items-center gap-2.5">
                <button id="resetDefaultsBtn" type="button" class="px-3.5 py-2.5 rounded-full text-xs font-bold text-gray-500 hover:bg-gray-100 transition">
                    Reset Default
                </button>
                <button id="saveCustomizeBtn" type="button" class="btn-clay-pink flex-1 py-2.5 px-5 rounded-full text-sm font-bold">
                    Save Changes ♥
                </button>
            </div>
        </div>
    </div>

    <!-- Interactive Logic & Gentle Web Audio Synthesizer -->
    <script>
        // Application State
        let currentScreen = 1;
        let revealedPills = [false, false, false];
        let isLetterExpanded = false;
        let soundEnabled = true;
        let audioCtx = null;

        // Default Messages & GIFs
        const DEFAULT_CONTENT = {
            s1Title: "Hey Cutiepie",
            s1Sub: "Can we talk for a moment? There's something important I want to tell you.",
            gifS1: "P.gif",
            gifS2: "Q.gif",
            gifS4Left: "",
            gifS4Right: "",
            s2Sub: "I know I hurt you... and I've been feeling bad about it.",
            pill1: "I messed up... and I'm really sorry for that.",
            pill2: "I promise I'll be better for you.",
            pill3: "Please forgive me... You mean so much to me.",
            letterHeading: "I'm Sorry",
            letterBody: "For hurting you and making you feel upset, I'm truly sorry. I never wanted to be the reason behind your tears or your silence. You matter to me more than I always manage to show, and I hate that I let you down. I promise to grow, to listen, and to be better for you every single day. Thank you for staying, for caring, and for being you. I'm really trying... and I hope you can forgive me."
        };

        /**
         * Gentle Web Audio API Soft Chime Synthesizer
         * Produces cute, warm music-box plucks on user interaction with zero external assets.
         */
        function playSoftChime(freq = 523.25, type = 'sine', duration = 0.35) {
            if (!soundEnabled) return;
            try {
                if (!audioCtx) {
                    const AudioContext = window.AudioContext || window.webkitAudioContext;
                    audioCtx = new AudioContext();
                }
                if (audioCtx.state === 'suspended') {
                    audioCtx.resume();
                }

                const osc = audioCtx.createOscillator();
                const gain = audioCtx.createGain();

                osc.type = type;
                osc.frequency.setValueAtTime(freq, audioCtx.currentTime);
                osc.frequency.exponentialRampToValueAtTime(freq * 1.015, audioCtx.currentTime + duration);

                gain.gain.setValueAtTime(0.001, audioCtx.currentTime);
                gain.gain.exponentialRampToValueAtTime(0.08, audioCtx.currentTime + 0.02);
                gain.gain.exponentialRampToValueAtTime(0.0001, audioCtx.currentTime + duration);

                osc.connect(gain);
                gain.connect(audioCtx.destination);

                osc.start();
                osc.stop(audioCtx.currentTime + duration);
            } catch (err) {
                // Gracefully ignore if browser blocks audio
            }
        }

        /**
         * Navigate smoothly between the 4 screens
         */
        function goToScreen(stepNumber) {
            if (isLetterExpanded && stepNumber !== 4) {
                collapseLetter();
            }

            const notes = [523.25, 587.33, 659.25, 783.99];
            playSoftChime(notes[stepNumber - 1] || 523.25);

            for (let i = 1; i <= 4; i++) {
                const el = document.getElementById(`screen-${i}`);
                if (i === stepNumber) {
                    el.classList.remove('screen-hidden');
                    el.classList.add('screen-active');
                } else {
                    el.classList.remove('screen-active');
                    el.classList.add('screen-hidden');
                }
            }

            document.querySelectorAll('#stepDots span').forEach(dot => {
                const dotStep = parseInt(dot.getAttribute('data-dot'), 10);
                if (dotStep === stepNumber) {
                    dot.className = 'w-5 h-2 rounded-full bg-pink-400 transition-all duration-300';
                } else if (dotStep < stepNumber) {
                    dot.className = 'w-2 h-2 rounded-full bg-pink-300 transition-all duration-300';
                } else {
                    dot.className = 'w-2 h-2 rounded-full bg-pink-200 transition-all duration-300';
                }
            });

            currentScreen = stepNumber;
        }

        /**
         * Step 3: Reveal individual pill messages on tap
         */
        function revealPill(index) {
            const pillEl = document.getElementById(`pill-${index}`);
            const frontEl = pillEl.querySelector('.pill-front');
            const backEl = pillEl.querySelector('.pill-back');

            if (!revealedPills[index]) {
                revealedPills[index] = true;
                const chordNotes = [587.33, 659.25, 783.99];
                playSoftChime(chordNotes[index], 'triangle', 0.45);

                frontEl.classList.add('hidden');
                backEl.classList.remove('hidden');
                requestAnimationFrame(() => {
                    backEl.classList.remove('opacity-0');
                    backEl.classList.add('opacity-100');
                });
            } else {
                playSoftChime(659.25, 'sine', 0.2);
            }

            const revealedCount = revealedPills.filter(Boolean).length;
            const nextBtn = document.getElementById('myMessageBtn');
            const hintText = document.getElementById('tapHintText');

            if (revealedCount === 3) {
                nextBtn.classList.remove('opacity-80');
                nextBtn.classList.add('opacity-100', 'scale-[1.02]');
                hintText.textContent = "All opened! Read my message ♥";
            } else {
                hintText.textContent = `${3 - revealedCount} more left to tap ✨`;
            }
        }

        /**
         * Handle "My message →" button on Step 3
         */
        let nudgeShown = false;
        function handleStep3Next() {
            const anyRevealed = revealedPills.some(Boolean);
            if (!anyRevealed && !nudgeShown) {
                nudgeShown = true;
                playSoftChime(392.00, 'sine', 0.25);
                const container = document.getElementById('pillsContainer');
                container.classList.remove('anim-shake');
                void container.offsetWidth;
                container.classList.add('anim-shake');
                document.getElementById('tapHintText').textContent = "Tap the hearts first! 💕";
                return;
            }
            goToScreen(4);
        }

        /**
         * Step 4: Expand / Collapse the "I'm Sorry" Floral Letter Card
         */
        function toggleLetterExpand() {
            if (!isLetterExpanded) {
                expandLetter();
            } else {
                collapseLetter();
            }
        }

        function expandLetter() {
            isLetterExpanded = true;
            playSoftChime(783.99, 'sine', 0.5);
            setTimeout(() => playSoftChime(1046.50, 'sine', 0.6), 110);

            const box = document.getElementById('finalLetterBox');
            const collapsed = document.getElementById('letterCollapsedView');
            const expanded = document.getElementById('letterExpandedView');

            box.classList.add('letter-expanded', 'bg-white');
            box.classList.remove('neu-inset-cream');
            collapsed.classList.add('hidden');
            expanded.classList.remove('hidden');
            expanded.classList.add('flex');
        }

        function collapseLetter() {
            isLetterExpanded = false;
            playSoftChime(523.25, 'sine', 0.25);

            const box = document.getElementById('finalLetterBox');
            const collapsed = document.getElementById('letterCollapsedView');
            const expanded = document.getElementById('letterExpandedView');

            box.classList.remove('letter-expanded', 'bg-white');
            box.classList.add('neu-inset-cream');
            expanded.classList.add('hidden');
            expanded.classList.remove('flex');
            collapsed.classList.remove('hidden');
        }

        /**
         * Reset entire flow to Screen 1 so it can be replayed
         */
        function resetExperience() {
            collapseLetter();
            revealedPills = [false, false, false];
            nudgeShown = false;

            for (let i = 0; i < 3; i++) {
                const pillEl = document.getElementById(`pill-${i}`);
                const frontEl = pillEl.querySelector('.pill-front');
                const backEl = pillEl.querySelector('.pill-back');
                frontEl.classList.remove('hidden');
                backEl.classList.add('hidden', 'opacity-0');
                backEl.classList.remove('opacity-100');
            }

            const nextBtn = document.getElementById('myMessageBtn');
            nextBtn.classList.add('opacity-80');
            nextBtn.classList.remove('opacity-100', 'scale-[1.02]');
            document.getElementById('tapHintText').textContent = "Tap each one ✨";

            goToScreen(1);
        }

        /**
         * Sound Toggle Handler
         */
        document.getElementById('soundToggleBtn').addEventListener('click', () => {
            soundEnabled = !soundEnabled;
            document.getElementById('iconSoundOn').classList.toggle('hidden', !soundEnabled);
            document.getElementById('iconSoundOff').classList.toggle('hidden', soundEnabled);
            if (soundEnabled) {
                playSoftChime(659.25);
            }
        });

        /**
         * Apply or clear a custom GIF for a specific slot ('s1', 's2', 's4-left', 's4-right')
         */
        function applyGifSlot(slot, url) {
            const imgEl = document.getElementById(`gif-img-${slot}`);
            const svgEl = document.getElementById(`svg-${slot}`);
            if (!imgEl || !svgEl) return;

            const trimmed = (url || '').trim();
            if (trimmed) {
                imgEl.src = trimmed;
                imgEl.classList.remove('hidden');
                svgEl.classList.add('hidden');
            } else {
                imgEl.removeAttribute('src');
                imgEl.classList.add('hidden');
                svgEl.classList.remove('hidden');
            }
        }

        /**
         * Fallback to the built-in SVG character if a GIF URL fails to load
         */
        function handleGifError(slot) {
            const imgEl = document.getElementById(`gif-img-${slot}`);
            const svgEl = document.getElementById(`svg-${slot}`);
            if (imgEl && svgEl) {
                imgEl.classList.add('hidden');
                svgEl.classList.remove('hidden');
            }
        }

        /**
         * Open the Personalize modal and focus a specific GIF URL input
         */
        function openCustomizeToSlot(inputId) {
            playSoftChime(587.33, 'sine', 0.2);
            modal.classList.remove('hidden');
            modal.classList.add('flex');
            const targetInput = document.getElementById(inputId);
            if (targetInput) {
                setTimeout(() => {
                    targetInput.scrollIntoView({ behavior: 'smooth', block: 'center' });
                    targetInput.focus();
                }, 80);
            }
        }

        /**
         * Customization Modal Logic
         */
        const modal = document.getElementById('customizeModal');

        document.getElementById('openCustomizeBtn').addEventListener('click', () => {
            playSoftChime(587.33, 'sine', 0.2);
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        });

        document.getElementById('closeCustomizeBtn').addEventListener('click', () => {
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        });

        document.getElementById('saveCustomizeBtn').addEventListener('click', () => {
            playSoftChime(783.99, 'sine', 0.35);

            const s1Title = document.getElementById('input-s1-title').value.trim() || DEFAULT_CONTENT.s1Title;
            const s1Sub = document.getElementById('input-s1-sub').value.trim() || DEFAULT_CONTENT.s1Sub;
            const gifS1 = document.getElementById('input-gif-s1').value.trim();
            const gifS2 = document.getElementById('input-gif-s2').value.trim();
            const gifS4Left = document.getElementById('input-gif-s4-left').value.trim();
            const gifS4Right = document.getElementById('input-gif-s4-right').value.trim();
            const s2Sub = document.getElementById('input-s2-sub').value.trim() || DEFAULT_CONTENT.s2Sub;
            const p1 = document.getElementById('input-pill-1').value.trim() || DEFAULT_CONTENT.pill1;
            const p2 = document.getElementById('input-pill-2').value.trim() || DEFAULT_CONTENT.pill2;
            const p3 = document.getElementById('input-pill-3').value.trim() || DEFAULT_CONTENT.pill3;
            const lHeading = document.getElementById('input-letter-heading').value.trim() || DEFAULT_CONTENT.letterHeading;
            const lBody = document.getElementById('input-letter-body').value.trim() || DEFAULT_CONTENT.letterBody;

            document.getElementById('display-s1-title').textContent = s1Title;
            document.getElementById('display-s1-sub').textContent = s1Sub;
            applyGifSlot('s1', gifS1);
            applyGifSlot('s2', gifS2);
            applyGifSlot('s4-left', gifS4Left);
            applyGifSlot('s4-right', gifS4Right);
            document.getElementById('display-s2-sub').textContent = s2Sub;
            document.getElementById('display-pill-1').textContent = p1;
            document.getElementById('display-pill-2').textContent = p2;
            document.getElementById('display-pill-3').textContent = p3;
            document.getElementById('display-s4-card-title').textContent = lHeading;
            document.getElementById('display-letter-heading').textContent = lHeading;
            document.getElementById('display-letter-body').textContent = lBody;

            modal.classList.add('hidden');
            modal.classList.remove('flex');
        });

        document.getElementById('resetDefaultsBtn').addEventListener('click', () => {
            document.getElementById('input-s1-title').value = DEFAULT_CONTENT.s1Title;
            document.getElementById('input-s1-sub').value = DEFAULT_CONTENT.s1Sub;
            document.getElementById('input-gif-s1').value = DEFAULT_CONTENT.gifS1;
            document.getElementById('input-gif-s2').value = DEFAULT_CONTENT.gifS2;
            document.getElementById('input-gif-s4-left').value = DEFAULT_CONTENT.gifS4Left;
            document.getElementById('input-gif-s4-right').value = DEFAULT_CONTENT.gifS4Right;
            document.getElementById('input-s2-sub').value = DEFAULT_CONTENT.s2Sub;
            document.getElementById('input-pill-1').value = DEFAULT_CONTENT.pill1;
            document.getElementById('input-pill-2').value = DEFAULT_CONTENT.pill2;
            document.getElementById('input-pill-3').value = DEFAULT_CONTENT.pill3;
            document.getElementById('input-letter-heading').value = DEFAULT_CONTENT.letterHeading;
            document.getElementById('input-letter-body').value = DEFAULT_CONTENT.letterBody;
            playSoftChime(440, 'sine', 0.2);
        });

        // Keyboard accessibility for interactive cards
        document.querySelectorAll('[role="button"]').forEach(el => {
            el.addEventListener('keydown', (e) => {
                if (e.key === 'Enter' || e.key === ' ') {
                    e.preventDefault();
                    el.click();
                }
            });
        });
    </script>
</body>
</html>
