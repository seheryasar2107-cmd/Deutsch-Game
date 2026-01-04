[index.html](https://github.com/user-attachments/files/24423647/index.html)
<!DOCTYPE html>
<html lang="de">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="apple-mobile-web-app-title" content="Elektalk">
    <meta name="mobile-web-app-capable" content="yes">
    <title>Elektalk - Elektras Sprechhilfe</title>
    <style>
        /* Video liste stilleri */
        .video-list-container {
            margin-top: 20px;
            border: 1px solid #ddd;
            border-radius: 10px;
            padding: 15px;
            background-color: #f9f9f9;
            max-height: 300px;
            overflow-y: auto;
        }
        
        .video-list-title {
            font-size: 18px;
            color: #7E57C2;
            margin-bottom: 10px;
            padding-bottom: 5px;
            border-bottom: 2px solid #7E57C2;
        }
        
        .video-item {
            display: flex;
            align-items: center;
            padding: 10px;
            margin-bottom: 8px;
            background-color: white;
            border-radius: 8px;
            border-left: 4px solid #9B82B5;
            box-shadow: 0 2px 4px rgba(0,0,0,0.1);
            transition: transform 0.2s;
        }
        
        .video-item:hover {
            transform: translateY(-2px);
            box-shadow: 0 4px 8px rgba(0,0,0,0.15);
        }
        
        .video-icon {
            font-size: 24px;
            margin-right: 15px;
            color: #7E57C2;
        }
        
        .video-info {
            flex: 1;
        }
        
        .video-name {
            font-weight: bold;
            color: #333;
            margin-bottom: 3px;
            word-break: break-word;
        }
        
        .video-details {
            font-size: 12px;
            color: #666;
        }
        
        .video-controls {
            display: flex;
            gap: 5px;
        }
        
        .play-btn, .delete-btn {
            padding: 6px 12px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 12px;
            font-weight: bold;
        }
        
        .play-btn {
            background-color: #4CAF50;
            color: white;
        }
        
        .delete-btn {
            background-color: #f44336;
            color: white;
        }
        
        .empty-list {
            text-align: center;
            color: #888;
            font-style: italic;
            padding: 20px;
        }
        
        .modal-content {
            max-height: 85vh !important;
            overflow-y: auto !important;
        }
        
        .upload-status {
            padding: 10px;
            margin: 10px 0;
            border-radius: 5px;
            font-weight: bold;
        }
        
        .upload-success {
            background-color: #d4edda;
            color: #155724;
            border: 1px solid #c3e6cb;
        }
        
        .upload-error {
            background-color: #f8d7da;
            color: #721c24;
            border: 1px solid #f5c6cb;
        }
        
        /* Temel stiller */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            -webkit-tap-highlight-color: transparent;
            -webkit-user-select: none;
            user-select: none;
        }

        body {
            font-family: 'Arial', sans-serif;
            background-color: #F8F5FC;
            height: 100vh;
            width: 100vw;
            display: flex;
            flex-direction: column;
            overflow: hidden;
            touch-action: manipulation;
        }

        .header {
            background-color: #9B82B5;
            color: white;
            text-align: center;
            padding: 10px 5px;
            font-weight: bold;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            flex-shrink: 0;
        }

        .logo {
            font-size: clamp(1.5rem, 5vw, 2.5rem);
            margin-bottom: 3px;
        }

        .subtitle {
            font-size: clamp(0.7rem, 3vw, 1rem);
            opacity: 0.9;
        }

        .mode-selector {
            display: flex;
            justify-content: center;
            background-color: #EDE7F6;
            padding: 8px 5px;
            border-bottom: 1px solid #D1C4E9;
            flex-shrink: 0;
            flex-wrap: wrap;
        }

        .mode-btn {
            padding: clamp(8px, 2vw, 12px) clamp(15px, 4vw, 30px);
            margin: 0 clamp(5px, 2vw, 10px);
            border: none;
            border-radius: 20px;
            background-color: #B39DDB;
            color: white;
            font-size: clamp(14px, 4vw, 18px);
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
            min-width: 120px;
        }

        .mode-btn.active {
            background-color: #7E57C2;
            box-shadow: 0 4px 8px rgba(126, 87, 194, 0.3);
        }

        .main-container {
            flex: 1;
            display: flex;
            padding: 10px;
            gap: 10px;
            align-items: center;
            justify-content: center;
            min-height: 0;
        }

        .learning-mode .button-container {
            width: 80% !important;
            height: 90%;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
        }

        .learning-mode .button-container.hidden {
            display: none !important;
        }

        .communication-mode .button-container {
            width: 48%;
            height: 90%;
        }

        .button-container {
            display: flex;
            justify-content: center;
            align-items: center;
            transition: all 0.3s ease;
        }

        .big-button {
            width: 100%;
            height: 100%;
            border: none;
            border-radius: 25px;
            font-weight: 900;
            color: white;
            cursor: pointer;
            box-shadow: 
                0 8px 20px rgba(0,0,0,0.15),
                inset 0 4px 8px rgba(255,255,255,0.2);
            transition: transform 0.1s, box-shadow 0.1s;
            display: flex;
            justify-content: center;
            align-items: center;
            touch-action: manipulation;
        }

        .big-button:active {
            transform: scale(0.97);
            box-shadow: 
                0 4px 10px rgba(0,0,0,0.1),
                inset 0 2px 5px rgba(0,0,0,0.1);
        }

        .ja-button {
            background: linear-gradient(145deg, #2ECC71, #27AE60);
        }

        .nein-button {
            background: linear-gradient(145deg, #E74C3C, #C0392B);
        }

        /* Küçük oynatma butonu - SADECE NEIN İÇİN */
        .small-play-button {
            width: 80px;
            height: 80px;
            border-radius: 50%;
            background-color: #9B82B5;
            color: white;
            border: none;
            font-size: 30px;
            cursor: pointer;
            box-shadow: 0 4px 8px rgba(0,0,0,0.2);
            transition: transform 0.2s;
            display: flex;
            justify-content: center;
            align-items: center;
            opacity: 0.7;
            margin-top: 20px;
            flex-shrink: 0;
        }

        .small-play-button:active {
            transform: scale(0.95);
        }

        .small-play-button.hidden {
            display: none !important;
        }

        .reinforcement-area {
            display: none;
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            background-color: black;
            border-radius: 15px;
            z-index: 100;
            box-shadow: 0 15px 30px rgba(0,0,0,0.5);
        }

        #reinforcementVideo {
            width: 100%;
            height: 100%;
            border-radius: 15px;
            object-fit: contain;
        }

        .video-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0,0,0,0.7);
            z-index: 99;
            display: none;
        }

        .control-panel {
            display: flex;
            justify-content: space-around;
            background-color: white;
            padding: 15px 10px !important;
            border-top: 2px solid #D1C4E9;
            flex-shrink: 0;
            flex-wrap: wrap;
            gap: 10px;
        }

        .control-btn {
            padding: 12px 20px !important;
            background-color: #9B82B5;
            color: white;
            border: none;
            border-radius: 20px;
            font-size: 16px !important;
            cursor: pointer;
            transition: background-color 0.3s;
            min-width: 140px !important;
            flex: 1;
            max-width: 200px;
            font-weight: bold;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
        }

        .control-btn:hover {
            background-color: #7E57C2;
            transform: translateY(-2px);
            box-shadow: 0 6px 12px rgba(0,0,0,0.15);
        }

        .control-btn:active {
            transform: translateY(0);
        }

        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0,0,0,0.8);
            z-index: 1000;
            overflow-y: auto;
        }

        .modal-content {
            background-color: white;
            margin: 5% auto;
            padding: 20px;
            border-radius: 15px;
            width: 90%;
            max-width: 800px;
            max-height: 80vh;
            overflow-y: auto;
        }

        .modal-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
            padding-bottom: 10px;
            border-bottom: 2px solid #9B82B5;
        }

        .modal-title {
            font-size: 24px;
            color: #7E57C2;
        }

        .close-btn {
            background: none;
            border: none;
            font-size: 30px;
            cursor: pointer;
            color: #7E57C2;
        }

        .tab-buttons {
            display: flex;
            margin-bottom: 20px;
        }

        .tab-btn {
            flex: 1;
            padding: 10px;
            background-color: #EDE7F6;
            border: none;
            border-bottom: 3px solid transparent;
            cursor: pointer;
            font-weight: bold;
        }

        .tab-btn.active {
            background-color: #D1C4E9;
            border-bottom: 3px solid #7E57C2;
        }

        .tab-content {
            display: none;
        }

        .tab-content.active {
            display: block;
        }

        .time-inputs {
            display: flex;
            gap: 10px;
            margin: 10px 0;
        }

        .time-input {
            flex: 1;
            padding: 8px;
            border: 1px solid #ddd;
            border-radius: 5px;
        }

        .add-video-btn {
            background-color: #4CAF50;
            color: white;
            padding: 10px 20px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            margin-top: 10px;
            font-weight: bold;
        }

        .upload-section {
            border: 2px dashed #7E57C2;
            border-radius: 10px;
            padding: 20px;
            text-align: center;
            margin: 20px 0;
            background-color: #F8F5FC;
        }

        .upload-instructions {
            color: #666;
            margin-bottom: 15px;
        }

        .file-input-wrapper {
            margin-top: 15px;
        }

        .hidden {
            display: none !important;
        }
        
        /* Responsive Design */
        @media (min-width: 1024px) and (orientation: landscape) {
            .main-container {
                flex-direction: row;
                gap: 20px;
                padding: 20px;
            }
            
            .button-container {
                width: 48%;
                height: 90%;
            }
            
            .big-button {
                font-size: 200px;
                border-radius: 35px;
            }
            
            .learning-mode .button-container {
                width: 70% !important;
            }
            
            .reinforcement-area {
                width: 80%;
                height: 70%;
            }
            
            .control-btn {
                font-size: 16px;
                padding: 12px 20px;
            }
            
            /* Küçük oynatma butonu için */
            .small-play-button {
                width: 100px;
                height: 100px;
                font-size: 40px;
            }
        }

        @media (max-width: 767px) and (orientation: portrait) {
            .main-container {
                flex-direction: column;
                gap: 10px;
                padding: 10px;
                height: 60vh;
            }
            
            .button-container {
                width: 95%;
                height: 48%;
            }
            
            .big-button {
                font-size: 100px;
                border-radius: 25px;
            }
            
            .learning-mode .button-container {
                width: 90% !important;
                height: 80% !important;
            }
            
            .reinforcement-area {
                width: 95%;
                height: 50%;
            }
            
            .control-panel {
                padding: 10px 5px;
                gap: 8px;
            }
            
            .control-btn {
                font-size: 14px;
                padding: 10px 15px;
                min-width: 120px;
            }
            
            .modal-content {
                margin: 10% auto;
                padding: 15px;
                width: 95%;
            }
            
            /* Küçük oynatma butonu için */
            .small-play-button {
                width: 60px;
                height: 60px;
                font-size: 24px;
            }
        }

        /* iOS için tam ekran modu */
        @media (display-mode: standalone) {
            .header {
                padding-top: env(safe-area-inset-top);
            }
            .control-panel {
                padding-bottom: env(safe-area-inset-bottom);
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <div class="header">
        <div class="logo">⚡ ELEKTALK ⚡</div>
        <div class="subtitle">Elektras Sprechhilfe</div>
    </div>

    <!-- Modus Auswahl -->
    <div class="mode-selector">
        <button class="mode-btn active" id="learnModeBtn">LERNMODUL</button>
        <button class="mode-btn" id="commModeBtn">KOMMUNIKATIONSMODUL</button>
    </div>

    <!-- Hauptbereich -->
    <div class="main-container learning-mode" id="mainContainer">
        <!-- JA Container - Lernmodul'da tek gösterilecek -->
        <div class="button-container" id="jaContainer">
            <button class="big-button ja-button" id="jaBtn">JA</button>
        </div>
        
        <!-- NEIN Container - Lernmodul'da tek gösterilecek -->
        <div class="button-container hidden" id="neinContainer">
            <button class="big-button nein-button" id="neinBtn">NEIN</button>
            <!-- SADECE NEIN için oynatma butonu -->
            <button class="small-play-button" id="neinPlayBtn">▶️</button>
        </div>
        
        <!-- Communication modu için her iki buton -->
        <div class="button-container hidden" id="jaCommContainer">
            <button class="big-button ja-button" id="jaCommBtn">JA</button>
        </div>
        <div class="button-container hidden" id="neinCommContainer">
            <button class="big-button nein-button" id="neinCommBtn">NEIN</button>
        </div>
    </div>

    <!-- Video Verstärker -->
    <div class="video-overlay" id="videoOverlay"></div>
    <div class="reinforcement-area" id="reinforcementArea">
        <video id="reinforcementVideo" playsinline>
            Ihr Browser unterstützt das Video-Tag nicht.
        </video>
    </div>

    <!-- Kontrollpanel -->
    <div class="control-panel">
        <button class="control-btn" id="wordSelectorBtn">WORT WÄHLEN</button>
        <button class="control-btn" id="videoManagerBtn">VIDEO MANAGER</button>
        <button class="control-btn" id="settingsBtn">EINSTELLUNGEN</button>
    </div>

    <!-- Video Manager Modal -->
    <div class="modal" id="videoManagerModal">
        <div class="modal-content">
            <div class="modal-header">
                <h2 class="modal-title">📹 Video Manager</h2>
                <button class="close-btn" id="closeModalBtn">&times;</button>
            </div>
            
            <div class="tab-buttons">
                <button class="tab-btn active" data-tab="ja-videos">JA Videos (0)</button>
                <button class="tab-btn" data-tab="nein-videos">NEIN Videos (0)</button>
                <button class="tab-btn" data-tab="unwanted-videos">Ungewünschte Videos (0)</button>
            </div>
            
            <!-- JA Videos Tab -->
            <div class="tab-content active" id="ja-videos">
                <h3>Verstärker Videos für JA</h3>
                <p>Laden Sie mehrere Videos hoch. Sie werden abwechselnd abgespielt, wenn JA gedrückt wird.</p>
                
                <div class="upload-section">
                    <p class="upload-instructions">📁 Klicken Sie hier oder ziehen Sie Videos hierher</p>
                    <div class="file-input-wrapper">
                        <input type="file" id="jaVideoInput" accept="video/*" multiple style="display: none;">
                        <button class="add-video-btn" id="jaSelectBtn">Video(s) auswählen</button>
                    </div>
                    <p><small>Unterstützte Formate: MP4, WebM, MOV (max. 50MB)</small></p>
                </div>
                
                <div class="time-inputs">
                    <input type="number" id="jaStartTime" class="time-input" placeholder="Startzeit (Sekunden)" min="0" step="0.1">
                    <input type="number" id="jaEndTime" class="time-input" placeholder="Endzeit (Sekunden)" min="0" step="0.1">
                </div>
                <small>Leer lassen für gesamtes Video</small>
                
                <div id="jaUploadStatus" class="upload-status" style="display: none;"></div>
                
                <!-- YÜKLENEN VİDEOLARIN LİSTESİ -->
                <div class="video-list-container">
                    <div class="video-list-title">Hochgeladene Videos:</div>
                    <div id="jaVideoList">
                        <div class="empty-list">Noch keine Videos hochgeladen</div>
                    </div>
                </div>
            </div>
            
            <!-- NEIN Videos Tab -->
            <div class="tab-content" id="nein-videos">
                <h3>Verstärker Videos für NEIN</h3>
                <p>Laden Sie mehrere Videos hoch. Sie werden abwechselnd abgespielt, wenn NEIN gedrückt wird.</p>
                
                <div class="upload-section">
                    <p class="upload-instructions">📁 Klicken Sie hier oder ziehen Sie Videos hierher</p>
                    <div class="file-input-wrapper">
                        <input type="file" id="neinVideoInput" accept="video/*" multiple style="display: none;">
                        <button class="add-video-btn" id="neinSelectBtn">Video(s) auswählen</button>
                    </div>
                    <p><small>Unterstützte Formate: MP4, WebM, MOV (max. 50MB)</small></p>
                </div>
                
                <div class="time-inputs">
                    <input type="number" id="neinStartTime" class="time-input" placeholder="Startzeit (Sekunden)" min="0" step="0.1">
                    <input type="number" id="neinEndTime" class="time-input" placeholder="Endzeit (Sekunden)" min="0" step="0.1">
                </div>
                <small>Leer lassen für gesamtes Video</small>
                
                <div id="neinUploadStatus" class="upload-status" style="display: none;"></div>
                
                <!-- YÜKLENEN VİDEOLARIN LİSTESİ -->
                <div class="video-list-container">
                    <div class="video-list-title">Hochgeladene Videos:</div>
                    <div id="neinVideoList">
                        <div class="empty-list">Noch keine Videos hochgeladen</div>
                    </div>
                </div>
            </div>
            
            <!-- Ungewünschte Videos Tab -->
            <div class="tab-content" id="unwanted-videos">
                <h3>Ungewünschte Videos (für Lernmodul NEIN)</h3>
                <p>Laden Sie mehrere ungewünschte Videos hoch. Sie werden durch den kleinen Play-Button unter dem NEIN-Button abgespielt.</p>
                
                <div class="upload-section">
                    <p class="upload-instructions">📁 Klicken Sie hier oder ziehen Sie Videos hierher</p>
                    <div class="file-input-wrapper">
                        <input type="file" id="unwantedVideoInput" accept="video/*" multiple style="display: none;">
                        <button class="add-video-btn" id="unwantedSelectBtn">Video(s) auswählen</button>
                    </div>
                    <p><small>Unterstützte Formate: MP4, WebM, MOV (max. 50MB)</small></p>
                </div>
                
                <div class="time-inputs">
                    <input type="number" id="unwantedStartTime" class="time-input" placeholder="Startzeit (Sekunden)" min="0" step="0.1">
                    <input type="number" id="unwantedEndTime" class="time-input" placeholder="Endzeit (Sekunden)" min="0" step="0.1">
                </div>
                <small>Leer lassen für gesamtes Video</small>
                
                <div id="unwantedUploadStatus" class="upload-status" style="display: none;"></div>
                
                <!-- YÜKLENEN VİDEOLARIN LİSTESİ -->
                <div class="video-list-container">
                    <div class="video-list-title">Hochgeladene ungewünschte Videos:</div>
                    <div id="unwantedVideoList">
                        <div class="empty-list">Noch keine ungewünschten Videos hochgeladen</div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Einstellungen Modal -->
    <div class="modal" id="settingsModal">
        <div class="modal-content">
            <div class="modal-header">
                <h2 class="modal-title">⚙️ Einstellungen</h2>
                <button class="close-btn" id="closeSettingsBtn">&times;</button>
            </div>
            
            <div style="margin: 20px 0;">
                <h3>Video Einstellungen</h3>
                <label style="display: block; margin: 10px 0;">
                    <input type="checkbox" id="enableNeinVideos" checked>
                    Videos für NEIN aktivieren
                </label>
                
                <label style="display: block; margin: 10px 0;">
                    Video Dauer (Sekunden):
                    <input type="number" id="videoDuration" min="3" max="300" value="8" style="width: 80px; padding: 5px;">
                </label>
                <small>Maximal 300 Sekunden (5 Minuten)</small>
            </div>
            
            <div style="margin: 20px 0;">
                <h3>Statistik</h3>
                <p>JA Videos: <span id="jaVideoCount">0</span></p>
                <p>NEIN Videos: <span id="neinVideoCount">0</span></p>
                <p>Ungewünschte Videos: <span id="unwantedVideoCount">0</span></p>
            </div>
            
            <div style="margin: 20px 0;">
                <h3>Datenverwaltung</h3>
                <button class="add-video-btn" id="exportDataBtn">Daten exportieren</button>
                <button class="add-video-btn" id="importDataBtn" style="background-color: #2196F3;">Daten importieren</button>
                <button class="add-video-btn" id="clearDataBtn" style="background-color: #f44336;">Alle Daten löschen</button>
            </div>
        </div>
    </div>

    <script>
        // ============ ELEMENTE ============
        const elements = {
            mainContainer: document.getElementById('mainContainer'),
            jaBtn: document.getElementById('jaBtn'),
            neinBtn: document.getElementById('neinBtn'),
            learnModeBtn: document.getElementById('learnModeBtn'),
            commModeBtn: document.getElementById('commModeBtn'),
            jaContainer: document.getElementById('jaContainer'),
            neinContainer: document.getElementById('neinContainer'),
            jaCommContainer: document.getElementById('jaCommContainer'),
            neinCommContainer: document.getElementById('neinCommContainer'),
            jaCommBtn: document.getElementById('jaCommBtn'),
            neinCommBtn: document.getElementById('neinCommBtn'),
            reinforcementArea: document.getElementById('reinforcementArea'),
            reinforcementVideo: document.getElementById('reinforcementVideo'),
            videoOverlay: document.getElementById('videoOverlay'),
            videoManagerModal: document.getElementById('videoManagerModal'),
            settingsModal: document.getElementById('settingsModal'),
            closeModalBtn: document.getElementById('closeModalBtn'),
            closeSettingsBtn: document.getElementById('closeSettingsBtn'),
            jaVideoInput: document.getElementById('jaVideoInput'),
            neinVideoInput: document.getElementById('neinVideoInput'),
            unwantedVideoInput: document.getElementById('unwantedVideoInput'),
            jaSelectBtn: document.getElementById('jaSelectBtn'),
            neinSelectBtn: document.getElementById('neinSelectBtn'),
            unwantedSelectBtn: document.getElementById('unwantedSelectBtn'),
            jaVideoList: document.getElementById('jaVideoList'),
            neinVideoList: document.getElementById('neinVideoList'),
            unwantedVideoList: document.getElementById('unwantedVideoList'),
            jaUploadStatus: document.getElementById('jaUploadStatus'),
            neinUploadStatus: document.getElementById('neinUploadStatus'),
            unwantedUploadStatus: document.getElementById('unwantedUploadStatus'),
            // Oynatma butonu - SADECE NEIN için
            neinPlayBtn: document.getElementById('neinPlayBtn')
        };

        // ============ APP STATE ============
        const state = {
            currentMode: 'learning',
            currentWord: 'ja',
            isVideoPlaying: false,
            currentPlayingVideoType: null,
            currentPlayingVideoId: null,
            videoDuration: 8,
            enableNeinVideos: true,
            jaVideos: [],
            neinVideos: [],
            unwantedVideos: [],
            currentVideoIndex: { ja: 0, nein: 0, unwanted: 0 },
            // Video zamanlarını saklamak için
            videoPlaybackTimes: {},
            // Video oynatma timeout'u
            videoTimeout: null
        };

        // ============ SPRACHAUSGABE ============
        function speakGerman(text) {
            if ('speechSynthesis' in window) {
                const utterance = new SpeechSynthesisUtterance(text);
                utterance.lang = 'de-DE';
                utterance.rate = 0.9;
                utterance.pitch = 1.0;
                speechSynthesis.speak(utterance);
            }
        }

        // ============ VIDEO LISTE GÖSTER ============
        function updateVideoListDisplay(videoType) {
            let videos, videoListElement, tabButton, tabName;
            
            if (videoType === 'ja') {
                videos = state.jaVideos;
                videoListElement = elements.jaVideoList;
                tabButton = document.querySelector(`.tab-btn[data-tab="ja-videos"]`);
                tabName = "JA Videos";
            } else if (videoType === 'nein') {
                videos = state.neinVideos;
                videoListElement = elements.neinVideoList;
                tabButton = document.querySelector(`.tab-btn[data-tab="nein-videos"]`);
                tabName = "NEIN Videos";
            } else if (videoType === 'unwanted') {
                videos = state.unwantedVideos;
                videoListElement = elements.unwantedVideoList;
                tabButton = document.querySelector(`.tab-btn[data-tab="unwanted-videos"]`);
                tabName = "Ungewünschte Videos";
            } else {
                return;
            }
            
            if (tabButton) {
                tabButton.textContent = `${tabName} (${videos.length})`;
            }
            
            videoListElement.innerHTML = '';
            
            if (videos.length === 0) {
                const message = videoType === 'unwanted' 
                    ? 'Noch keine ungewünschten Videos hochgeladen' 
                    : 'Noch keine Videos hochgeladen';
                videoListElement.innerHTML = `<div class="empty-list">${message}</div>`;
                return;
            }
            
            videos.forEach((video, index) => {
                const videoItem = document.createElement('div');
                videoItem.className = 'video-item';
                videoItem.dataset.id = video.id;
                
                const sizeMB = (video.size / (1024 * 1024)).toFixed(2);
                const lastTime = state.videoPlaybackTimes[video.id] || 0;
                
                videoItem.innerHTML = `
                    <div class="video-icon">🎬</div>
                    <div class="video-info">
                        <div class="video-name">${video.name}</div>
                        <div class="video-details">
                            ${sizeMB} MB • 
                            ${video.startTime ? `Start: ${video.startTime}s` : ''}
                            ${video.endTime ? `Ende: ${video.endTime}s` : ''}
                            ${lastTime > 0 ? `• Fortsetzen: ${lastTime.toFixed(1)}s` : ''}
                        </div>
                    </div>
                    <div class="video-controls">
                        <button class="play-btn" onclick="previewVideo('${videoType}', ${index})">▶️ Abspielen</button>
                        <button class="delete-btn" onclick="deleteVideo('${videoType}', ${index})">🗑️ Löschen</button>
                    </div>
                `;
                
                videoListElement.appendChild(videoItem);
            });
            
            updateStatistics();
        }

        // ============ VIDEO ÖNİZLEME ============
        window.previewVideo = function(videoType, index) {
            let videos;
            if (videoType === 'ja') {
                videos = state.jaVideos;
            } else if (videoType === 'nein') {
                videos = state.neinVideos;
            } else if (videoType === 'unwanted') {
                videos = state.unwantedVideos;
            } else {
                return;
            }
            
            const video = videos[index];
            
            if (!video) return;
            
            const videoUrl = URL.createObjectURL(video.file);
            
            const modal = document.createElement('div');
            modal.style.cssText = `
                position: fixed; top: 0; left: 0; width: 100%; height: 100%; 
                background-color: rgba(0,0,0,0.9); z-index: 2000; 
                display: flex; justify-content: center; align-items: center;
            `;
            
            const content = document.createElement('div');
            content.style.cssText = `
                background-color: white; padding: 20px; border-radius: 10px; 
                max-width: 90%; max-height: 90%; overflow: auto; text-align: center;
                width: 600px;
            `;
            
            const title = document.createElement('h3');
            title.textContent = `Vorschau: ${video.name}`;
            title.style.marginBottom = '15px';
            title.style.color = '#7E57C2';
            
            const videoElement = document.createElement('video');
            videoElement.src = videoUrl;
            videoElement.controls = true;
            videoElement.style.cssText = 'width: 100%; max-height: 400px; border-radius: 5px;';
            
            // Son kaldığı yerden başlat
            const lastTime = state.videoPlaybackTimes[video.id] || 0;
            if (lastTime > 0) {
                videoElement.currentTime = lastTime;
            } else if (video.startTime) {
                videoElement.currentTime = video.startTime;
            }
            
            const info = document.createElement('p');
            info.textContent = `Größe: ${(video.size / (1024 * 1024)).toFixed(2)} MB`;
            info.style.margin = '10px 0';
            info.style.color = '#666';
            
            const closeBtn = document.createElement('button');
            closeBtn.textContent = 'Schließen';
            closeBtn.style.cssText = `
                margin-top: 10px; padding: 10px 20px; background-color: #7E57C2; 
                color: white; border: none; border-radius: 5px; cursor: pointer;
                font-weight: bold;
            `;
            
            closeBtn.addEventListener('click', () => {
                // Videoyu kapatırken son zamanı kaydet
                state.videoPlaybackTimes[video.id] = videoElement.currentTime;
                saveVideoPlaybackTimes();
                
                document.body.removeChild(modal);
                URL.revokeObjectURL(videoUrl);
                videoElement.pause();
            });
            
            content.appendChild(title);
            content.appendChild(videoElement);
            content.appendChild(info);
            content.appendChild(closeBtn);
            modal.appendChild(content);
            document.body.appendChild(modal);
            
            videoElement.play().catch(e => {
                console.log('Autoplay blockiert, Nutzer muss Play drücken');
            });
        };

        // ============ VIDEO SİLME ============
        window.deleteVideo = function(videoType, index) {
            if (!confirm('Video wirklich löschen?')) return;
            
            let videos, storageKey;
            if (videoType === 'ja') {
                videos = state.jaVideos;
                storageKey = 'elektalk_jaVideos';
            } else if (videoType === 'nein') {
                videos = state.neinVideos;
                storageKey = 'elektalk_neinVideos';
            } else if (videoType === 'unwanted') {
                videos = state.unwantedVideos;
                storageKey = 'elektalk_unwantedVideos';
            } else {
                return;
            }
            
            const deletedVideo = videos[index];
            
            // Video playback zamanını da sil
            delete state.videoPlaybackTimes[deletedVideo.id];
            saveVideoPlaybackTimes();
            
            videos.splice(index, 1);
            localStorage.setItem(storageKey, JSON.stringify(videos));
            
            updateVideoListDisplay(videoType);
            
            const statusMessage = videoType === 'unwanted' 
                ? `Ungewünschtes Video "${deletedVideo.name}" gelöscht`
                : `Video "${deletedVideo.name}" gelöscht`;
            
            showUploadStatus(videoType, statusMessage, 'success');
        };

        // ============ VIDEO YÜKLEME ============
        function setupFileUpload() {
            elements.jaSelectBtn.addEventListener('click', () => {
                elements.jaVideoInput.click();
            });
            
            elements.jaVideoInput.addEventListener('change', async (e) => {
                await handleFileUpload('ja', e.target.files);
                e.target.value = '';
            });
            
            elements.neinSelectBtn.addEventListener('click', () => {
                elements.neinVideoInput.click();
            });
            
            elements.neinVideoInput.addEventListener('change', async (e) => {
                await handleFileUpload('nein', e.target.files);
                e.target.value = '';
            });
            
            elements.unwantedSelectBtn.addEventListener('click', () => {
                elements.unwantedVideoInput.click();
            });
            
            elements.unwantedVideoInput.addEventListener('change', async (e) => {
                await handleFileUpload('unwanted', e.target.files);
                e.target.value = '';
            });
        }
        
        async function handleFileUpload(videoType, files) {
            if (files.length === 0) return;
            
            let statusElement, startTimeInput, endTimeInput;
            
            if (videoType === 'ja') {
                statusElement = elements.jaUploadStatus;
                startTimeInput = document.getElementById('jaStartTime');
                endTimeInput = document.getElementById('jaEndTime');
            } else if (videoType === 'nein') {
                statusElement = elements.neinUploadStatus;
                startTimeInput = document.getElementById('neinStartTime');
                endTimeInput = document.getElementById('neinEndTime');
            } else if (videoType === 'unwanted') {
                statusElement = elements.unwantedUploadStatus;
                startTimeInput = document.getElementById('unwantedStartTime');
                endTimeInput = document.getElementById('unwantedEndTime');
            } else {
                return;
            }
            
            const startTime = parseFloat(startTimeInput.value) || null;
            const endTime = parseFloat(endTimeInput.value) || null;
            
            let successCount = 0;
            let errorCount = 0;
            
            for (let i = 0; i < files.length; i++) {
                const file = files[i];
                
                if (file.size > 50 * 1024 * 1024) {
                    showUploadStatus(videoType, `Datei zu groß (max 50MB): ${file.name}`, 'error');
                    errorCount++;
                    continue;
                }
                
                try {
                    const videoData = {
                        id: Date.now() + i + Math.random(),
                        name: file.name,
                        file: file,
                        size: file.size,
                        type: file.type,
                        startTime: startTime,
                        endTime: endTime
                    };
                    
                    if (videoType === 'ja') {
                        state.jaVideos.push(videoData);
                        localStorage.setItem('elektalk_jaVideos', JSON.stringify(state.jaVideos));
                    } else if (videoType === 'nein') {
                        state.neinVideos.push(videoData);
                        localStorage.setItem('elektalk_neinVideos', JSON.stringify(state.neinVideos));
                    } else if (videoType === 'unwanted') {
                        state.unwantedVideos.push(videoData);
                        localStorage.setItem('elektalk_unwantedVideos', JSON.stringify(state.unwantedVideos));
                    }
                    
                    successCount++;
                    
                } catch (error) {
                    console.error('Upload Fehler:', error);
                    errorCount++;
                    showUploadStatus(videoType, `Fehler bei ${file.name}`, 'error');
                }
            }
            
            if (successCount > 0) {
                const typeName = videoType === 'unwanted' ? 'ungewünschte' : videoType;
                showUploadStatus(videoType, 
                    `✅ ${successCount} ${typeName} Video(s) erfolgreich hochgeladen`, 
                    'success'
                );
                updateVideoListDisplay(videoType);
            }
            
            if (errorCount > 0) {
                showUploadStatus(videoType, 
                    `⚠️ ${errorCount} Video(s) konnten nicht hochgeladen werden`, 
                    'error'
                );
            }
            
            startTimeInput.value = '';
            endTimeInput.value = '';
        }
        
        function showUploadStatus(videoType, message, type) {
            let statusElement;
            if (videoType === 'ja') {
                statusElement = elements.jaUploadStatus;
            } else if (videoType === 'nein') {
                statusElement = elements.neinUploadStatus;
            } else if (videoType === 'unwanted') {
                statusElement = elements.unwantedUploadStatus;
            } else {
                return;
            }
            
            statusElement.textContent = message;
            statusElement.className = `upload-status upload-${type}`;
            statusElement.style.display = 'block';
            
            setTimeout(() => {
                statusElement.style.display = 'none';
            }, 5000);
        }

        // ============ VIDEO PLAYBACK ZAMANLARINI KAYDET ============
        function saveVideoPlaybackTimes() {
            localStorage.setItem('elektalk_videoPlaybackTimes', JSON.stringify(state.videoPlaybackTimes));
        }

        // ============ VİDEOLARI LocalStorage'den YÜKLE ============
        function loadVideosFromStorage() {
            try {
                const savedJaVideos = localStorage.getItem('elektalk_jaVideos');
                const savedNeinVideos = localStorage.getItem('elektalk_neinVideos');
                const savedUnwantedVideos = localStorage.getItem('elektalk_unwantedVideos');
                const savedSettings = localStorage.getItem('elektalk_settings');
                const savedPlaybackTimes = localStorage.getItem('elektalk_videoPlaybackTimes');
                
                if (savedJaVideos) {
                    const jaVideosData = JSON.parse(savedJaVideos);
                    state.jaVideos = jaVideosData.map(video => {
                        return {
                            ...video,
                            file: video.file ? new File([], video.name, { type: video.type }) : null
                        };
                    });
                }
                
                if (savedNeinVideos) {
                    const neinVideosData = JSON.parse(savedNeinVideos);
                    state.neinVideos = neinVideosData.map(video => {
                        return {
                            ...video,
                            file: video.file ? new File([], video.name, { type: video.type }) : null
                        };
                    });
                }
                
                if (savedUnwantedVideos) {
                    const unwantedVideosData = JSON.parse(savedUnwantedVideos);
                    state.unwantedVideos = unwantedVideosData.map(video => {
                        return {
                            ...video,
                            file: video.file ? new File([], video.name, { type: video.type }) : null
                        };
                    });
                }
                
                if (savedSettings) {
                    const settings = JSON.parse(savedSettings);
                    state.videoDuration = settings.videoDuration || 8;
                    state.enableNeinVideos = settings.enableNeinVideos !== false;
                }
                
                if (savedPlaybackTimes) {
                    state.videoPlaybackTimes = JSON.parse(savedPlaybackTimes);
                }
                
                updateVideoListDisplay('ja');
                updateVideoListDisplay('nein');
                updateVideoListDisplay('unwanted');
                updateSettingsUI();
                
            } catch (error) {
                console.error('Fehler beim Laden der Videos:', error);
            }
        }

        // ============ STATISTIK GÜNCELLE ============
        function updateStatistics() {
            document.getElementById('jaVideoCount').textContent = state.jaVideos.length;
            document.getElementById('neinVideoCount').textContent = state.neinVideos.length;
            document.getElementById('unwantedVideoCount').textContent = state.unwantedVideos.length;
        }

        // ============ VIDEO VERSTÄRKER ============
        function getRandomVideo(videoType) {
            let videos;
            if (videoType === 'ja') {
                videos = state.jaVideos;
            } else if (videoType === 'nein') {
                videos = state.neinVideos;
            } else if (videoType === 'unwanted') {
                videos = state.unwantedVideos;
            } else {
                return null;
            }
            
            if (videos.length === 0) {
                return null;
            }
            
            const index = state.currentVideoIndex[videoType];
            state.currentVideoIndex[videoType] = (index + 1) % videos.length;
            
            return videos[index];
        }

        function showReinforcement(videoType) {
            if (state.isVideoPlaying && state.currentPlayingVideoType === videoType) {
                return; // Aynı video zaten oynuyor
            }
            
            if (state.isVideoPlaying) {
                // Başka bir video oynuyorsa, önce onu durdur ve zamanını kaydet
                hideReinforcement();
                // Kısa bir gecikme ekle
                setTimeout(() => showReinforcement(videoType), 300);
                return;
            }
            
            if (videoType === 'nein' && !state.enableNeinVideos) {
                return;
            }
            
            const videoData = getRandomVideo(videoType);
            
            if (!videoData) {
                console.log(`Keine Videos verfügbar für ${videoType}`);
                return;
            }
            
            state.isVideoPlaying = true;
            state.currentPlayingVideoType = videoType;
            state.currentPlayingVideoId = videoData.id;
            
            const videoUrl = URL.createObjectURL(videoData.file);
            elements.reinforcementVideo.src = videoUrl;
            
            // Başlangıç zamanını hesapla (son kaldığı yer veya startTime)
            let startTime = videoData.startTime || 0;
            const lastTime = state.videoPlaybackTimes[videoData.id];
            
            if (lastTime !== undefined && lastTime > 0) {
                // Videoyu son kaldığı yerden başlat
                // Eğer video bitmişse (endTime'a ulaşmışsa) baştan başlat
                const maxVideoTime = videoData.endTime || elements.reinforcementVideo.duration || Infinity;
                if (lastTime < maxVideoTime - 0.5) { // 0.5 saniye tolerans
                    startTime = lastTime;
                }
            }
            
            // Videoyu başlat
            elements.reinforcementVideo.currentTime = startTime;
            
            elements.reinforcementArea.style.display = 'block';
            elements.videoOverlay.style.display = 'block';
            
            elements.reinforcementVideo.play().then(() => {
                // Video oynatma süresi kontrolü için timeout
                const userDuration = state.videoDuration * 1000; // milisaniyeye çevir
                const videoEndTime = videoData.endTime || elements.reinforcementVideo.duration || Infinity;
                
                // Video için maksimum oynatma süresini hesapla
                let maxPlayTime = userDuration;
                
                // Eğer video daha kısa ise, video süresini kullan
                if (videoEndTime !== Infinity) {
                    const remainingVideoTime = (videoEndTime - startTime) * 1000;
                    maxPlayTime = Math.min(userDuration, remainingVideoTime);
                }
                
                // Maksimum süre sonunda videoyu durdur
                if (maxPlayTime > 0) {
                    clearTimeout(state.videoTimeout);
                    state.videoTimeout = setTimeout(() => {
                        if (state.isVideoPlaying && state.currentPlayingVideoId === videoData.id) {
                            hideReinforcement();
                            URL.revokeObjectURL(videoUrl);
                        }
                    }, maxPlayTime);
                }
                
            }).catch(e => {
                console.log("Video Fehler:", e);
                hideReinforcement();
                URL.revokeObjectURL(videoUrl);
            });
            
            // Video ilerledikçe zamanı kaydet
            const timeUpdateHandler = function() {
                if (state.currentPlayingVideoId && state.isVideoPlaying) {
                    state.videoPlaybackTimes[state.currentPlayingVideoId] = this.currentTime;
                }
            };
            
            elements.reinforcementVideo.addEventListener('timeupdate', timeUpdateHandler);
            
            // Video bittiğinde de zamanı kaydet
            elements.reinforcementVideo.addEventListener('ended', function() {
                if (state.currentPlayingVideoId === videoData.id) {
                    // Video bitti, zamanı sıfırla (bir sonraki sefer baştan başlasın)
                    state.videoPlaybackTimes[videoData.id] = 0;
                    saveVideoPlaybackTimes();
                    hideReinforcement();
                    URL.revokeObjectURL(videoUrl);
                }
            });
        }

        function hideReinforcement() {
            clearTimeout(state.videoTimeout);
            
            if (state.currentPlayingVideoId && state.isVideoPlaying) {
                // Son zamanı kaydet
                const currentTime = elements.reinforcementVideo.currentTime;
                state.videoPlaybackTimes[state.currentPlayingVideoId] = currentTime;
                saveVideoPlaybackTimes();
                
                // Video listesini güncelle (zaman bilgisini göstersin)
                if (state.currentPlayingVideoType) {
                    updateVideoListDisplay(state.currentPlayingVideoType);
                }
            }
            
            elements.reinforcementArea.style.display = 'none';
            elements.videoOverlay.style.display = 'none';
            elements.reinforcementVideo.pause();
            elements.reinforcementVideo.currentTime = 0;
            elements.reinforcementVideo.src = '';
            
            // Event listener'ları temizle
            elements.reinforcementVideo.removeEventListener('timeupdate', () => {});
            elements.reinforcementVideo.removeEventListener('ended', () => {});
            
            state.isVideoPlaying = false;
            state.currentPlayingVideoType = null;
            state.currentPlayingVideoId = null;
            state.videoTimeout = null;
        }

        // ============ MODUS WECHSELN ============
        function switchMode(mode) {
            state.currentMode = mode;
            
            elements.learnModeBtn.classList.toggle('active', mode === 'learning');
            elements.commModeBtn.classList.toggle('active', mode === 'communication');
            elements.mainContainer.className = `main-container ${mode}-mode`;
            
            if (mode === 'learning') {
                elements.jaContainer.classList.remove('hidden');
                elements.neinContainer.classList.add('hidden');
                elements.jaCommContainer.classList.add('hidden');
                elements.neinCommContainer.classList.add('hidden');
                
                elements.jaContainer.classList.toggle('hidden', state.currentWord !== 'ja');
                elements.neinContainer.classList.toggle('hidden', state.currentWord !== 'nein');
            } else {
                elements.jaContainer.classList.add('hidden');
                elements.neinContainer.classList.add('hidden');
                elements.jaCommContainer.classList.remove('hidden');
                elements.neinCommContainer.classList.remove('hidden');
            }
        }

        function switchWord(word) {
            if (word !== 'ja' && word !== 'nein') return;
            state.currentWord = word;
            
            if (state.currentMode === 'learning') {
                elements.jaContainer.classList.toggle('hidden', word !== 'ja');
                elements.neinContainer.classList.toggle('hidden', word !== 'nein');
            }
            
            speakGerman(word);
        }

        // ============ EINSTELLUNGEN UI ============
        function updateSettingsUI() {
            document.getElementById('enableNeinVideos').checked = state.enableNeinVideos;
            document.getElementById('videoDuration').value = state.videoDuration;
            updateStatistics();
        }

        // ============ BUTTON HANDLER ============
        function handleJaButton() {
            elements.jaBtn.style.transform = 'scale(0.95)';
            setTimeout(() => {
                elements.jaBtn.style.transform = 'scale(1)';
            }, 100);
            
            speakGerman("Ja");
            
            if (state.currentMode === 'learning' && state.currentWord === 'ja') {
                setTimeout(() => showReinforcement('ja'), 300);
            }
        }

        function handleNeinButton() {
            elements.neinBtn.style.transform = 'scale(0.95)';
            setTimeout(() => {
                elements.neinBtn.style.transform = 'scale(1)';
            }, 100);
            
            speakGerman("Nein");
            
            // Eğer istenmeyen video oynuyorsa, durdur ve JA videosunu oynat
            if (state.isVideoPlaying && state.currentPlayingVideoType === 'unwanted') {
                hideReinforcement();
                setTimeout(() => showReinforcement('ja'), 300);
            } else if (state.currentMode === 'learning' && state.currentWord === 'nein') {
                // Normal NEIN videosunu oynat
                setTimeout(() => showReinforcement('nein'), 300);
            }
        }

        function handleNeinPlayButton() {
            elements.neinPlayBtn.style.transform = 'scale(0.95)';
            setTimeout(() => {
                elements.neinPlayBtn.style.transform = 'scale(1)';
            }, 100);
            
            // İstenmeyen video oynat
            setTimeout(() => showReinforcement('unwanted'), 300);
        }

        // Communication modu için buton handler'ları
        function handleJaCommButton() {
            elements.jaCommBtn.style.transform = 'scale(0.95)';
            setTimeout(() => {
                elements.jaCommBtn.style.transform = 'scale(1)';
            }, 100);
            
            speakGerman("Ja");
        }

        function handleNeinCommButton() {
            elements.neinCommBtn.style.transform = 'scale(0.95)';
            setTimeout(() => {
                elements.neinCommBtn.style.transform = 'scale(1)';
            }, 100);
            
            speakGerman("Nein");
        }

        // ============ EVENT LISTENER ============
        document.addEventListener('DOMContentLoaded', () => {
            // Lernmodul butonları
            elements.jaBtn.addEventListener('click', handleJaButton);
            elements.neinBtn.addEventListener('click', handleNeinButton);
            
            // Communication modu butonları
            elements.jaCommBtn.addEventListener('click', handleJaCommButton);
            elements.neinCommBtn.addEventListener('click', handleNeinCommButton);
            
            // Oynatma butonu - SADECE NEIN için
            elements.neinPlayBtn.addEventListener('click', handleNeinPlayButton);
            
            // Touch Events - Lernmodul
            elements.jaBtn.addEventListener('touchstart', function(e) {
                e.preventDefault();
                handleJaButton();
            }, { passive: false });
            
            elements.neinBtn.addEventListener('touchstart', function(e) {
                e.preventDefault();
                handleNeinButton();
            }, { passive: false });
            
            // Touch Events - Communication
            elements.jaCommBtn.addEventListener('touchstart', function(e) {
                e.preventDefault();
                handleJaCommButton();
            }, { passive: false });
            
            elements.neinCommBtn.addEventListener('touchstart', function(e) {
                e.preventDefault();
                handleNeinCommButton();
            }, { passive: false });
            
            // Touch Event - Oynatma butonu
            elements.neinPlayBtn.addEventListener('touchstart', function(e) {
                e.preventDefault();
                handleNeinPlayButton();
            }, { passive: false });
            
            // Modus Wechsel
            elements.learnModeBtn.addEventListener('click', () => switchMode('learning'));
            elements.commModeBtn.addEventListener('click', () => switchMode('communication'));
            
            // Video Overlay
            elements.videoOverlay.addEventListener('click', hideReinforcement);
            
            // Wortauswahl
            document.getElementById('wordSelectorBtn').addEventListener('click', () => {
                const word = prompt("Welches Wort möchten Sie unterrichten? (ja/nein)", state.currentWord);
                if (word === 'ja' || word === 'nein') {
                    switchWord(word);
                }
            });
            
            // Video Manager Modal
            document.getElementById('videoManagerBtn').addEventListener('click', () => {
                elements.videoManagerModal.style.display = 'block';
            });
            
            elements.closeModalBtn.addEventListener('click', () => {
                elements.videoManagerModal.style.display = 'none';
            });
            
            // Einstellungen Modal
            document.getElementById('settingsBtn').addEventListener('click', () => {
                elements.settingsModal.style.display = 'block';
            });
            
            elements.closeSettingsBtn.addEventListener('click', () => {
                elements.settingsModal.style.display = 'none';
            });
            
            // Tab Buttons
            document.querySelectorAll('.tab-btn').forEach(btn => {
                btn.addEventListener('click', function() {
                    document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
                    document.querySelectorAll('.tab-content').forEach(c => c.classList.remove('active'));
                    
                    this.classList.add('active');
                    document.getElementById(this.dataset.tab).classList.add('active');
                });
            });
            
            // File Upload Setup
            setupFileUpload();
            
            // Einstellungen speichern
            document.getElementById('enableNeinVideos').addEventListener('change', function() {
                state.enableNeinVideos = this.checked;
                localStorage.setItem('elektalk_settings', JSON.stringify({
                    videoDuration: state.videoDuration,
                    enableNeinVideos: state.enableNeinVideos
                }));
            });
            
            document.getElementById('videoDuration').addEventListener('change', function() {
                state.videoDuration = parseInt(this.value) || 8;
                if (state.videoDuration > 300) state.videoDuration = 300;
                if (state.videoDuration < 3) state.videoDuration = 3;
                localStorage.setItem('elektalk_settings', JSON.stringify({
                    videoDuration: state.videoDuration,
                    enableNeinVideos: state.enableNeinVideos
                }));
            });
            
            // Daten exportieren
            document.getElementById('exportDataBtn').addEventListener('click', () => {
                const data = {
                    jaVideos: state.jaVideos.map(v => ({
                        name: v.name,
                        size: v.size,
                        type: v.type,
                        startTime: v.startTime,
                        endTime: v.endTime
                    })),
                    neinVideos: state.neinVideos.map(v => ({
                        name: v.name,
                        size: v.size,
                        type: v.type,
                        startTime: v.startTime,
                        endTime: v.endTime
                    })),
                    unwantedVideos: state.unwantedVideos.map(v => ({
                        name: v.name,
                        size: v.size,
                        type: v.type,
                        startTime: v.startTime,
                        endTime: v.endTime
                    })),
                    videoPlaybackTimes: state.videoPlaybackTimes,
                    settings: {
                        videoDuration: state.videoDuration,
                        enableNeinVideos: state.enableNeinVideos
                    }
                };
                
                const blob = new Blob([JSON.stringify(data, null, 2)], { type: 'application/json' });
                const url = URL.createObjectURL(blob);
                const a = document.createElement('a');
                a.href = url;
                a.download = 'elektalk-backup.json';
                document.body.appendChild(a);
                a.click();
                document.body.removeChild(a);
                URL.revokeObjectURL(url);
                
                alert('Daten erfolgreich exportiert!');
            });
            
            // Daten importieren
            document.getElementById('importDataBtn').addEventListener('click', () => {
                const input = document.createElement('input');
                input.type = 'file';
                input.accept = '.json';
                input.onchange = (e) => {
                    const file = e.target.files[0];
                    const reader = new FileReader();
                    
                    reader.onload = (event) => {
                        try {
                            const data = JSON.parse(event.target.result);
                            
                            if (confirm('Achtung! Diese Aktion überschreibt alle aktuellen Videos. Fortfahren?')) {
                                state.jaVideos = data.jaVideos || [];
                                state.neinVideos = data.neinVideos || [];
                                state.unwantedVideos = data.unwantedVideos || [];
                                state.videoPlaybackTimes = data.videoPlaybackTimes || {};
                                
                                if (data.settings) {
                                    state.videoDuration = data.settings.videoDuration || 8;
                                    state.enableNeinVideos = data.settings.enableNeinVideos !== false;
                                }
                                
                                localStorage.setItem('elektalk_jaVideos', JSON.stringify(state.jaVideos));
                                localStorage.setItem('elektalk_neinVideos', JSON.stringify(state.neinVideos));
                                localStorage.setItem('elektalk_unwantedVideos', JSON.stringify(state.unwantedVideos));
                                localStorage.setItem('elektalk_videoPlaybackTimes', JSON.stringify(state.videoPlaybackTimes));
                                localStorage.setItem('elektalk_settings', JSON.stringify({
                                    videoDuration: state.videoDuration,
                                    enableNeinVideos: state.enableNeinVideos
                                }));
                                
                                updateVideoListDisplay('ja');
                                updateVideoListDisplay('nein');
                                updateVideoListDisplay('unwanted');
                                updateSettingsUI();
                                
                                alert('Daten erfolgreich importiert! Bitte laden Sie die Video-Dateien erneut hoch.');
                            }
                            
                        } catch (error) {
                            alert('Fehler beim Importieren: ' + error.message);
                        }
                    };
                    
                    reader.readAsText(file);
                };
                
                input.click();
            });
            
            // Alle Daten löschen
            document.getElementById('clearDataBtn').addEventListener('click', () => {
                if (confirm('Wirklich ALLE Videos, Playback-Zeiten und Einstellungen löschen?')) {
                    localStorage.clear();
                    state.jaVideos = [];
                    state.neinVideos = [];
                    state.unwantedVideos = [];
                    state.videoPlaybackTimes = {};
                    state.currentVideoIndex = { ja: 0, nein: 0, unwanted: 0 };
                    
                    updateVideoListDisplay('ja');
                    updateVideoListDisplay('nein');
                    updateVideoListDisplay('unwanted');
                    updateSettingsUI();
                    
                    alert('Alle Daten wurden gelöscht.');
                }
            });
            
            // Init App
            loadVideosFromStorage();
            switchMode('learning');
            switchWord('ja');
            
            console.log('✅ Elektalk App ist bereit!');
            console.log('Lernmodul: JA ve NEIN ayrı ayrı');
            console.log('Communication: Beide Buttons zusammen');
            console.log('Videolar kaldığı yerden devam eder');
            console.log('Video süresi sınırlaması: ' + state.videoDuration + ' saniye');
        });

        // Modal dışına tıklayınca kapat
        window.addEventListener('click', (event) => {
            if (event.target === elements.videoManagerModal) {
                elements.videoManagerModal.style.display = 'none';
            }
            if (event.target === elements.settingsModal) {
                elements.settingsModal.style.display = 'none';
            }
        });
    </script>
</body>
</html>
