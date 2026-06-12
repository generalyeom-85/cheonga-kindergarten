[cheonga-management.html](https://github.com/user-attachments/files/28881746/cheonga-management.html)
[index.html](https://github.com/user-attachments/files/28881751/index.html)<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>청아유치원 통합 관리 시스템 v16</title>
    <style>
        :root {
            --pink-light: #FFE4F0;
            --pink: #FFB8D9;
            --pink-deep: #FF9EC9;
            --sky-light: #E3F6FF;
            --sky: #B8E4F9;
            --sky-deep: #8ECDF5;
            --text: #5A6070;
            --text-soft: #8A90A0;
            --white: #FFFFFF;
            --radius-pill: 999px;
            --radius-soft: 24px;
            --shadow: 0 6px 20px rgba(184, 228, 249, 0.35);
            --transition: 0.3s cubic-bezier(0.34, 1.4, 0.64, 1);
        }

        body {
            font-family: 'Malgun Gothic', sans-serif;
            background: linear-gradient(135deg, var(--pink-light) 0%, var(--sky-light) 50%, #F8FCFF 100%);
            margin: 0;
            padding: 20px;
            color: var(--text);
            min-height: 100vh;
        }

        h1 {
            color: #6B8FA8;
            text-align: center;
            margin-bottom: 8px;
            font-size: 1.8rem;
        }

        h3 { color: #7A9BB5; }

        .subtitle {
            text-align: center;
            color: var(--text-soft);
            margin-bottom: 20px;
            font-size: 15px;
        }

        .container {
            display: flex;
            gap: 20px;
            max-width: 1400px;
            margin: 0 auto;
        }

        .class-section,
        .detail-section {
            background: rgba(255, 255, 255, 0.92);
            padding: 20px;
            border-radius: var(--radius-soft);
            box-shadow: var(--shadow);
            border: 2px solid rgba(255, 184, 217, 0.25);
        }

        .class-section { flex: 1.6; }
        .detail-section { flex: 1; height: fit-content; }

        .tabs {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            margin-bottom: 15px;
            border-bottom: 2px solid var(--sky);
            padding-bottom: 15px;
        }

        .age-tabs { margin-bottom: 0; padding-bottom: 12px; }

        .btn,
        .record-btn,
        .send-btn,
        .save-all-btn {
            transition: transform var(--transition), background var(--transition), box-shadow var(--transition);
        }

        .btn:hover,
        .record-btn:hover,
        .send-btn:hover,
        .save-all-btn:hover {
            transform: scale(1.06);
        }

        .btn {
            padding: 12px 22px;
            font-size: 15px;
            font-weight: bold;
            border: none;
            border-radius: var(--radius-pill);
            cursor: pointer;
            background: var(--sky-light);
            color: #6A9BB8;
            box-shadow: 0 3px 10px rgba(142, 205, 245, 0.25);
        }

        .btn.active {
            background: linear-gradient(135deg, var(--pink) 0%, var(--pink-deep) 100%);
            color: white;
            box-shadow: 0 4px 14px rgba(255, 158, 201, 0.45);
        }

        .btn-age.active {
            background: linear-gradient(135deg, var(--sky) 0%, var(--sky-deep) 100%);
            color: white;
            box-shadow: 0 4px 14px rgba(142, 205, 245, 0.45);
        }

        .btn-add {
            background: linear-gradient(135deg, #FFD4A8 0%, #FFC48A 100%);
            color: #9A6B3A;
            margin-left: auto;
            box-shadow: 0 3px 10px rgba(255, 196, 138, 0.35);
        }

        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(120px, 1fr));
            gap: 12px;
        }

        .card {
            background: linear-gradient(180deg, var(--white) 0%, var(--pink-light) 100%);
            border: 2px solid rgba(184, 228, 249, 0.6);
            border-radius: 20px;
            padding: 8px;
            text-align: center;
            transition: transform var(--transition), border-color var(--transition), box-shadow var(--transition);
            display: flex;
            flex-direction: column;
            align-items: stretch;
            gap: 6px;
        }

        .card:hover {
            transform: translateY(-4px) scale(1.03);
            border-color: var(--pink);
            box-shadow: 0 8px 20px rgba(255, 184, 217, 0.35);
        }

        .card.selected {
            border-color: var(--pink-deep);
            background: linear-gradient(180deg, var(--pink-light) 0%, var(--sky-light) 100%);
            box-shadow: 0 6px 18px rgba(255, 158, 201, 0.3);
        }

        .photo-box {
            width: 100%;
            aspect-ratio: 1;
            border: 2px dashed rgba(184, 228, 249, 0.9);
            border-radius: 16px;
            background: var(--white);
            display: flex;
            align-items: center;
            justify-content: center;
            overflow: hidden;
            cursor: pointer;
            transition: transform var(--transition), border-color var(--transition), background var(--transition);
        }

        .photo-box.has-photo { border-style: solid; border-color: var(--sky); }
        .photo-box:hover { border-color: var(--pink); transform: scale(1.04); }
        .photo-box.dragover { border-color: var(--pink-deep); background: var(--pink-light); transform: scale(1.05); }
        .photo-box img { width: 100%; height: 100%; object-fit: cover; display: block; pointer-events: none; }
        .photo-placeholder { font-size: 11px; color: #B0B8C8; line-height: 1.4; pointer-events: none; user-select: none; }
        .card-name { font-size: 13px; font-weight: bold; cursor: pointer; padding: 2px 0; word-break: keep-all; color: #6A7A8A; }
        .card-name:hover { color: #E88BB5; }

        .info-photo {
            width: 80px;
            height: 80px;
            object-fit: cover;
            border-radius: 16px;
            margin-bottom: 10px;
            border: 2px solid var(--pink);
            display: block;
        }

        .empty-msg {
            grid-column: 1 / -1;
            text-align: center;
            color: var(--text-soft);
            padding: 40px 20px;
            background: var(--sky-light);
            border-radius: 20px;
            border: 2px dashed var(--sky);
        }

        .info-box {
            background: linear-gradient(135deg, var(--sky-light) 0%, var(--pink-light) 100%);
            padding: 15px;
            border-radius: 18px;
            margin-bottom: 20px;
            font-size: 14px;
            line-height: 1.6;
            border: 1px solid rgba(255, 184, 217, 0.3);
        }

        .control-group {
            margin-bottom: 20px;
            padding: 15px;
            border: 1px solid rgba(184, 228, 249, 0.5);
            border-radius: 18px;
            background-color: rgba(255, 255, 255, 0.7);
        }

        .group-label {
            font-weight: bold;
            font-size: 15px;
            color: #E88BB5;
            margin-bottom: 10px;
            display: block;
        }

        select, input, textarea {
            width: 100%;
            padding: 10px 14px;
            border: 2px solid var(--sky);
            border-radius: 16px;
            box-sizing: border-box;
            margin-bottom: 8px;
            font-size: 14px;
            font-family: inherit;
            background: var(--white);
            transition: border-color var(--transition), box-shadow var(--transition);
        }

        select:focus, input:focus, textarea:focus {
            outline: none;
            border-color: var(--pink);
            box-shadow: 0 0 0 3px rgba(255, 184, 217, 0.3);
        }

        textarea { resize: vertical; min-height: 72px; line-height: 1.5; }
        .class-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }

        .record-row { display: flex; align-items: center; gap: 10px; flex-wrap: wrap; margin-top: 4px; }

        .record-btn {
            padding: 10px 20px;
            border: none;
            border-radius: var(--radius-pill);
            font-weight: bold;
            cursor: pointer;
            background: linear-gradient(135deg, var(--pink) 0%, var(--pink-deep) 100%);
            color: white;
            font-size: 14px;
            white-space: nowrap;
            box-shadow: 0 3px 12px rgba(255, 158, 201, 0.4);
        }

        .record-btn.recording {
            background: linear-gradient(135deg, #FF8EB8 0%, #FF6FA5 100%);
            animation: pulse 1.2s infinite;
        }

        .record-status { font-size: 12px; color: var(--text-soft); flex: 1; min-width: 180px; }
        @keyframes pulse { 0%, 100% { opacity: 1; } 50% { opacity: 0.7; } }

        .send-btn {
            width: 100%;
            padding: 15px;
            border: none;
            border-radius: var(--radius-pill);
            color: white;
            font-weight: bold;
            font-size: 17px;
            cursor: pointer;
            background: linear-gradient(135deg, var(--sky) 0%, var(--sky-deep) 100%);
            margin-bottom: 10px;
            box-shadow: 0 4px 14px rgba(142, 205, 245, 0.45);
        }

        .save-all-btn {
            width: 100%;
            padding: 12px;
            border: none;
            border-radius: var(--radius-pill);
            color: white;
            font-weight: bold;
            cursor: pointer;
            background: linear-gradient(135deg, var(--pink) 0%, var(--pink-deep) 100%);
            box-shadow: 0 4px 14px rgba(255, 158, 201, 0.45);
        }

        @media (max-width: 900px) {
            body { padding: 12px; }
            h1 { font-size: 1.35rem; line-height: 1.4; }
            .container { flex-direction: column; }
            .class-section, .detail-section { flex: none; width: 100%; }
            .btn { padding: 10px 14px; font-size: 13px; }
            .btn-add { margin-left: 0; flex: 1 1 100%; }
            .grid { grid-template-columns: repeat(auto-fill, minmax(95px, 1fr)); gap: 10px; }
            .class-grid { grid-template-columns: 1fr; }
        }
    </style>
</head>
<body>

    <h1>청아유치원 실시간 통합 관리 시스템</h1>
    <div class="subtitle" id="pageSubtitle">만 5세 형님반</div>

    <div class="container">
        <div class="class-section">
            <div class="tabs age-tabs" id="ageTabs"></div>
            <div class="tabs" id="classTabs"></div>
            <div class="grid" id="gridArea"></div>
        </div>
        
        <div class="detail-section">
            <h3>👦 아이 정보 및 기록</h3>
            <div class="info-box" id="selectedStudentInfo">아이를 선택해주세요.</div>
            
            <div id="inputPanel" style="display: none;">
                <div class="control-group">
                    <span class="group-label">⚙️ 기초 정보 수정</span>
                    <label style="font-size: 12px; color: #666;">이름 수정:</label>
                    <input type="text" id="nameEditInput">
                    <label style="font-size: 12px; color: #666;">기본 하원 수정:</label>
                    <input type="text" id="defaultBusInput">
                    <label style="font-size: 12px; color: #666;">연락처 (모):</label>
                    <input type="tel" id="motherPhoneInput" placeholder="예: 010-1234-5678">
                    <label style="font-size: 12px; color: #666;">연락처 (부):</label>
                    <input type="tel" id="fatherPhoneInput" placeholder="예: 010-1234-5678">
                </div>

                <div class="control-group">
                    <span class="group-label">🚌 오늘 하원 방식 변경</span>
                    <select id="dropOffSelect">
                        <option value="변경 없음">-- 변경 선택 --</option>
                        <option value="셔틀버스 (정상)">셔틀버스 (정상)</option>
                        <option value="자차 (부모님 픽업)">자차 (부모님 픽업)</option>
                        <option value="도보 하원">도보 하원</option>
                        <option value="방과후 학원차량">방과후 학원차량</option>
                    </select>
                </div>

                <div class="control-group">
                    <span class="group-label">💊 오늘 투약 안내</span>
                    <input type="text" id="medType" placeholder="약 종류">
                    <input type="text" id="medTime" placeholder="복용 시간">
                </div>

                <div class="control-group">
                    <span class="group-label">📢 오늘의 알림</span>
                    <textarea id="todayNoticeInput" rows="3" placeholder="오늘 알릴 내용을 입력하거나, 아래 녹음 버튼으로 말씀해 주세요."></textarea>
                    <div class="record-row">
                        <button type="button" class="record-btn" id="recordBtn" onclick="toggleVoiceRecord()">🎙️ 음성 녹음</button>
                        <span class="record-status" id="recordStatus">버튼을 누르고 말씀하시면 글자로 변환됩니다.</span>
                    </div>
                </div>

                <div class="control-group">
                    <span class="group-label">✏️ 종일반 수업 관리</span>
                    <div class="class-grid">
                        <input type="text" class="class-input" placeholder="수업 1">
                        <input type="text" class="class-input" placeholder="수업 2">
                        <input type="text" class="class-input" placeholder="수업 3">
                        <input type="text" class="class-input" placeholder="수업 4">
                        <input type="text" class="class-input" placeholder="수업 5">
                        <input type="text" class="class-input" placeholder="수업 6">
                    </div>
                </div>

                <button class="send-btn" onclick="sendNotification()">📢 실시간 알림 전송</button>
                <button class="save-all-btn" onclick="savePermanentData()">💾 정보 저장하기</button>
            </div>
        </div>
    </div>

    <script>
        const AGE_GROUPS = {
            3: {
                label: "만 3세",
                groupName: "막냇반",
                classes: [
                    { icon: "🌸", name: "고운반" },
                    { icon: "🍃", name: "잎새반" },
                    { icon: "🌷", name: "예쁜반" },
                    { icon: "☁️", name: "하늘반" }
                ]
            },
            4: {
                label: "만 4세",
                groupName: "둘째반",
                classes: [
                    { icon: "🌿", name: "풀잎반" },
                    { icon: "🌺", name: "향기반" },
                    { icon: "✨", name: "밝은반" }
                ]
            },
            5: {
                label: "만 5세",
                groupName: "형님반",
                classes: [
                    { icon: "🌳", name: "진솔반" },
                    { icon: "🌾", name: "찬솔반" },
                    { icon: "☀️", name: "해솔반" }
                ]
            }
        };

        const DEFAULT_DB = {
            3: {
                1: ["국서린", "김도윤", "김새봄", "김지이", "김태오", "나은우", "문찬우", "박연우", "손리안", "신건우", "신채이", "엄도하", "유서영", "윤소예", "이로희", "임하은", "정한솔", "한아린"],
                2: ["김동현", "김민재", "김범준", "김지한", "김예나", "김예하", "나유현", "문태호", "박서희", "박소윤", "백하니", "이선우", "이유주", "은서연", "장한별", "조은우", "정서원", "한채율"],
                3: ["기민재", "김시윤", "김라후", "김이담", "노지안", "박시후", "박은영", "박지윤", "윤도윤", "이해봄", "장유이", "장이한", "조수호", "지하윤", "진설아", "차유주", "최라온", "황준수"],
                4: ["김나은", "김이안", "김현우", "박성현", "박채희", "신나윤", "양시율", "이로운", "이해송", "전도윤", "조하율", "최서윤"]
            },
            4: {
                1: ["강범준", "강이진", "고태리", "김나윤", "김다온", "김단우", "김시윤", "김유연", "김이레", "김이서", "김준우", "민채아", "박지성", "심재이", "유선우", "유시안", "유시온", "임채빈", "제온", "최이솜", "허윤준"],
                2: ["강하민", "김도율", "김도준", "김도하", "김민채", "김아인", "김우빈", "맹소윤", "박다온", "박도현", "송지유", "신지호", "안루아", "안예지", "오연우", "이지한", "임도건", "조유진", "최채윤", "허도원"],
                3: ["구민준", "권하준", "김도하", "김라원", "김준서", "노라온", "노아연", "박시우", "박다윤", "박하엘", "배지안", "서유진", "서윤우", "손하빈", "윤지성", "이가윤", "이도현", "임수아", "정예원", "정은우", "정한별"]
            },
            5: {
                1: ["강윤슬", "강시현", "강유찬", "구민서", "김도율", "김유승", "김민안", "김이설", "김태민", "김하윤", "남소율", "박시은", "신하율", "심미소", "원소민", "위도윤", "유시아", "이승재", "이채아", "조연아", "소은우"],
                2: ["강시율", "강제나", "김나연", "김수아", "김수호", "김지우", "남궁율", "백도윤", "백시연", "백라온", "심태오", "양지온", "양지율", "이마루", "이승현", "이채원", "이해든", "지소율", "최하윤", "홍지유"],
                3: ["기민준", "김유진", "박건우", "안시우", "임이율", "오시우", "유수혁", "이하은", "이주원", "이고희", "이서윤", "임나연", "임지우", "임채원", "정유하", "주아윤", "최윤슬", "최서윤", "최예준", "최준서"]
            }
        };

        let selectedStudent = null;
        let currentAge = 5;
        let currentClassNum = 1;
        let recognition = null;
        let isRecording = false;

        const SpeechRecognitionAPI = window.SpeechRecognition || window.webkitSpeechRecognition;

        function todayKey() {
            return new Date().toISOString().slice(0, 10);
        }

        function namesKey(age) {
            return `ca_db_names_${age}`;
        }

        function infoKey(age, classNum, index) {
            return `ca_info_${age}_${classNum}_${index}`;
        }

        function dailyKey(age, classNum, index) {
            return `ca_daily_${todayKey()}_${age}_${classNum}_${index}`;
        }

        function migrateLegacyData() {
            const legacyNames = localStorage.getItem("ca_db5_names");
            if (legacyNames && !localStorage.getItem(namesKey(5))) {
                localStorage.setItem(namesKey(5), legacyNames);
            }
        }

        function getDefaultNames(age) {
            const defaults = structuredClone(DEFAULT_DB[age]);
            const classCount = AGE_GROUPS[age].classes.length;
            for (let i = 1; i <= classCount; i++) {
                if (!defaults[i]) defaults[i] = [];
            }
            return defaults;
        }

        function getClassList(data, classNum) {
            return data[classNum] || data[String(classNum)] || [];
        }

        function isEmptyOrPlaceholderRoster(age) {
            const saved = localStorage.getItem(namesKey(age));
            if (!saved) return true;

            const parsed = JSON.parse(saved);
            const classCount = AGE_GROUPS[age].classes.length;
            const lists = [];
            for (let i = 1; i <= classCount; i++) {
                lists.push(getClassList(parsed, i));
            }

            return lists.every(
                (names) =>
                    names.length === 0 ||
                    names.every((n) => !n || n.startsWith("새 원아"))
            );
        }

        function restorePreschoolRosters() {
            const seedKey = "ca_roster_seed_v2";
            if (localStorage.getItem(seedKey)) return;

            [3, 4].forEach((age) => {
                localStorage.setItem(namesKey(age), JSON.stringify(getDefaultNames(age)));
            });
            localStorage.setItem(seedKey, "1");
        }

        function getSavedNames(age) {
            migrateLegacyData();
            const defaults = getDefaultNames(age);
            const classCount = AGE_GROUPS[age].classes.length;

            const saved = localStorage.getItem(namesKey(age));
            if (!saved) {
                saveNames(age, defaults);
                return defaults;
            }

            if ((age === 3 || age === 4) && isEmptyOrPlaceholderRoster(age)) {
                saveNames(age, defaults);
                return defaults;
            }

            const parsed = JSON.parse(saved);
            let merged = false;

            for (let i = 1; i <= classCount; i++) {
                const savedClass = getClassList(parsed, i);
                const defaultClass = defaults[i] || [];
                if (savedClass.length === 0 && defaultClass.length > 0) {
                    parsed[i] = defaultClass;
                    merged = true;
                }
            }

            if (merged) saveNames(age, parsed);
            return parsed;
        }

        function saveNames(age, data) {
            localStorage.setItem(namesKey(age), JSON.stringify(data));
        }

        function getStudentInfo(age, classNum, index) {
            let saved = localStorage.getItem(infoKey(age, classNum, index));

            if (!saved && age === 5) {
                saved = localStorage.getItem(`ca_info_${classNum}_${index}`);
                if (saved) localStorage.setItem(infoKey(age, classNum, index), saved);
            }

            if (saved) return JSON.parse(saved);
            return {
                bus: `셔틀버스 ${(index % 3) + 1}호차`,
                motherPhone: "",
                fatherPhone: "",
                classes: ["", "", "", "", "", ""],
                photo: ""
            };
        }

        function saveStudentPhoto(age, classNum, index, photoDataUrl) {
            const info = getStudentInfo(age, classNum, index);
            info.photo = photoDataUrl;
            localStorage.setItem(infoKey(age, classNum, index), JSON.stringify(info));
        }

        function compressImage(file, maxSize = 200, quality = 0.75) {
            return new Promise((resolve, reject) => {
                const reader = new FileReader();
                reader.onload = (e) => {
                    const img = new Image();
                    img.onload = () => {
                        let w = img.width;
                        let h = img.height;
                        if (w > maxSize || h > maxSize) {
                            if (w > h) {
                                h = (h / w) * maxSize;
                                w = maxSize;
                            } else {
                                w = (w / h) * maxSize;
                                h = maxSize;
                            }
                        }
                        const canvas = document.createElement("canvas");
                        canvas.width = w;
                        canvas.height = h;
                        canvas.getContext("2d").drawImage(img, 0, 0, w, h);
                        resolve(canvas.toDataURL("image/jpeg", quality));
                    };
                    img.onerror = reject;
                    img.src = e.target.result;
                };
                reader.onerror = reject;
                reader.readAsDataURL(file);
            });
        }

        function updatePhotoBox(photoBox, photoDataUrl) {
            photoBox.innerHTML = "";
            if (photoDataUrl) {
                photoBox.classList.add("has-photo");
                const img = document.createElement("img");
                img.src = photoDataUrl;
                img.alt = "원아 사진";
                photoBox.appendChild(img);
            } else {
                photoBox.classList.remove("has-photo");
                const placeholder = document.createElement("span");
                placeholder.className = "photo-placeholder";
                placeholder.innerHTML = "사진<br>드래그";
                photoBox.appendChild(placeholder);
            }
        }

        function handlePhotoUpload(age, classNum, className, idx, studentName, file, photoBox) {
            if (!file || !file.type.startsWith("image/")) {
                alert("이미지 파일만 올릴 수 있습니다.");
                return;
            }

            compressImage(file)
                .then((dataUrl) => {
                    saveStudentPhoto(age, classNum, idx, dataUrl);
                    updatePhotoBox(photoBox, dataUrl);
                    selectStudent(age, classNum, className, idx, studentName);
                })
                .catch(() => alert("사진 저장에 실패했습니다."));
        }

        function createStudentCard(age, classNum, className, idx, studentName) {
            const card = document.createElement("div");
            card.className = "card";
            card.dataset.index = String(idx);

            const info = getStudentInfo(age, classNum, idx);
            const photoBox = document.createElement("div");
            photoBox.className = "photo-box";
            updatePhotoBox(photoBox, info.photo || "");

            const selectHandler = (e) => {
                e.stopPropagation();
                selectStudent(age, classNum, className, idx, studentName);
            };

            photoBox.onclick = selectHandler;
            photoBox.addEventListener("dragover", (e) => {
                e.preventDefault();
                e.stopPropagation();
                photoBox.classList.add("dragover");
            });
            photoBox.addEventListener("dragleave", (e) => {
                e.stopPropagation();
                photoBox.classList.remove("dragover");
            });
            photoBox.addEventListener("drop", (e) => {
                e.preventDefault();
                e.stopPropagation();
                photoBox.classList.remove("dragover");
                const file = e.dataTransfer.files[0];
                handlePhotoUpload(age, classNum, className, idx, studentName, file, photoBox);
            });

            const nameEl = document.createElement("div");
            nameEl.className = "card-name";
            nameEl.innerText = studentName;
            nameEl.onclick = selectHandler;

            card.appendChild(photoBox);
            card.appendChild(nameEl);
            return card;
        }

        function getDailyRecord(age, classNum, index) {
            let saved = localStorage.getItem(dailyKey(age, classNum, index));

            if (!saved && age === 5) {
                saved = localStorage.getItem(`ca_daily_${todayKey()}_${classNum}_${index}`);
                if (saved) localStorage.setItem(dailyKey(age, classNum, index), saved);
            }

            if (saved) return JSON.parse(saved);
            return { dropOff: "변경 없음", medType: "", medTime: "", todayNotice: "" };
        }

        function initSpeechRecognition() {
            if (!SpeechRecognitionAPI) return null;

            const rec = new SpeechRecognitionAPI();
            rec.lang = "ko-KR";
            rec.continuous = true;
            rec.interimResults = true;

            rec.onresult = (event) => {
                const input = document.getElementById("todayNoticeInput");
                let finalText = "";
                let interimText = "";

                for (let i = 0; i < event.results.length; i++) {
                    const text = event.results[i][0].transcript;
                    if (event.results[i].isFinal) {
                        finalText += text;
                    } else {
                        interimText += text;
                    }
                }

                const base = input.dataset.recordBase || "";
                input.value = (base + finalText + interimText).trim();

                if (selectedStudent) {
                    selectedStudent.todayNotice = input.value;
                    updateDisplay();
                }
            };

            rec.onend = () => {
                if (isRecording) {
                    try { rec.start(); } catch (e) { /* 이미 시작된 경우 무시 */ }
                } else {
                    updateRecordUI(false);
                }
            };

            rec.onerror = (event) => {
                if (event.error === "not-allowed") {
                    document.getElementById("recordStatus").innerText = "마이크 사용 권한을 허용해 주세요.";
                } else if (event.error !== "aborted" && event.error !== "no-speech") {
                    document.getElementById("recordStatus").innerText = `음성 인식 오류: ${event.error}`;
                }
                isRecording = false;
                updateRecordUI(false);
            };

            return rec;
        }

        function updateRecordUI(recording) {
            const btn = document.getElementById("recordBtn");
            const status = document.getElementById("recordStatus");
            btn.classList.toggle("recording", recording);
            btn.innerText = recording ? "⏹️ 녹음 중지" : "🎙️ 음성 녹음";
            status.innerText = recording
                ? "녹음 중입니다. 말씀하시면 아래 칸에 자동으로 입력됩니다."
                : "버튼을 누르고 말씀하시면 글자로 변환됩니다.";
        }

        function stopVoiceRecord() {
            if (!isRecording) return;
            isRecording = false;
            if (recognition) recognition.stop();
            const input = document.getElementById("todayNoticeInput");
            delete input.dataset.recordBase;
            updateRecordUI(false);
        }

        function toggleVoiceRecord() {
            if (!SpeechRecognitionAPI) {
                alert("이 브라우저는 음성 인식을 지원하지 않습니다.\nChrome 또는 Edge 브라우저를 사용해 주세요.");
                return;
            }

            if (!recognition) recognition = initSpeechRecognition();

            if (isRecording) {
                stopVoiceRecord();
                return;
            }

            const input = document.getElementById("todayNoticeInput");
            input.dataset.recordBase = input.value ? input.value + " " : "";

            isRecording = true;
            updateRecordUI(true);

            try {
                recognition.start();
            } catch (e) {
                isRecording = false;
                updateRecordUI(false);
                alert("녹음을 시작할 수 없습니다. 잠시 후 다시 시도해 주세요.");
            }
        }

        function saveDailyRecord(age, classNum, index, record) {
            localStorage.setItem(dailyKey(age, classNum, index), JSON.stringify(record));
        }

        function getAgeLabel(age) {
            const group = AGE_GROUPS[age];
            return `${group.label} ${group.groupName}`;
        }

        function updatePageTitle() {
            document.getElementById("pageSubtitle").innerText = getAgeLabel(currentAge);
        }

        function renderAgeTabs() {
            const container = document.getElementById("ageTabs");
            container.innerHTML = "";

            [3, 4, 5].forEach((age) => {
                const btn = document.createElement("button");
                btn.className = "btn btn-age" + (age === currentAge ? " active" : "");
                btn.innerText = getAgeLabel(age);
                btn.onclick = () => showAgeGroup(age);
                container.appendChild(btn);
            });
        }

        function renderClassTabs() {
            const container = document.getElementById("classTabs");
            container.innerHTML = "";

            AGE_GROUPS[currentAge].classes.forEach((cls, idx) => {
                const num = idx + 1;
                const btn = document.createElement("button");
                btn.className = "btn" + (num === currentClassNum ? " active" : "");
                btn.id = "classBtn" + num;
                btn.innerText = `${cls.icon} ${cls.name}`;
                btn.onclick = () => showClass(currentAge, num, cls.name);
                container.appendChild(btn);
            });

            const addBtn = document.createElement("button");
            addBtn.className = "btn btn-add";
            addBtn.innerText = "➕ 원아 추가";
            addBtn.onclick = addStudent;
            container.appendChild(addBtn);
        }

        function readFormValues() {
            return {
                name: document.getElementById("nameEditInput").value.trim(),
                bus: document.getElementById("defaultBusInput").value.trim(),
                motherPhone: document.getElementById("motherPhoneInput").value.trim(),
                fatherPhone: document.getElementById("fatherPhoneInput").value.trim(),
                dropOff: document.getElementById("dropOffSelect").value,
                medType: document.getElementById("medType").value.trim(),
                medTime: document.getElementById("medTime").value.trim(),
                todayNotice: document.getElementById("todayNoticeInput").value.trim(),
                classes: Array.from(document.querySelectorAll(".class-input")).map((i) => i.value)
            };
        }

        function fillForm(info, daily) {
            document.getElementById("nameEditInput").value = selectedStudent.name;
            document.getElementById("defaultBusInput").value = info.bus;
            document.getElementById("motherPhoneInput").value = info.motherPhone || "";
            document.getElementById("fatherPhoneInput").value = info.fatherPhone || "";
            document.getElementById("dropOffSelect").value = daily.dropOff;
            document.getElementById("medType").value = daily.medType;
            document.getElementById("medTime").value = daily.medTime;
            document.getElementById("todayNoticeInput").value = daily.todayNotice || "";

            const inputs = document.querySelectorAll(".class-input");
            info.classes.forEach((v, i) => {
                if (inputs[i]) inputs[i].value = v;
            });
        }

        function selectStudent(age, classNum, className, index, name) {
            stopVoiceRecord();

            const info = getStudentInfo(age, classNum, index);
            const daily = getDailyRecord(age, classNum, index);

            selectedStudent = {
                age,
                index,
                name,
                classNum,
                className,
                ageLabel: getAgeLabel(age),
                bus: info.bus,
                motherPhone: info.motherPhone || "",
                fatherPhone: info.fatherPhone || "",
                dropOff: daily.dropOff,
                medType: daily.medType,
                medTime: daily.medTime,
                todayNotice: daily.todayNotice || "",
                photo: info.photo || ""
            };

            document.getElementById("inputPanel").style.display = "block";
            fillForm(info, daily);
            updateDisplay();

            document.querySelectorAll(".card").forEach((card) => {
                card.classList.toggle("selected", Number(card.dataset.index) === index);
            });
        }

        function showClass(age, classNum, className) {
            stopVoiceRecord();
            currentAge = age;
            currentClassNum = classNum;
            const currentDb = getSavedNames(age);

            renderAgeTabs();
            renderClassTabs();
            updatePageTitle();

            const area = document.getElementById("gridArea");
            area.innerHTML = "";

            const students = currentDb[classNum] || [];
            if (students.length === 0) {
                const empty = document.createElement("div");
                empty.className = "empty-msg";
                empty.innerHTML = "등록된 원아가 없습니다.<br>위 <strong>➕ 원아 추가</strong> 버튼으로 이름을 추가해 주세요.";
                area.appendChild(empty);
            } else {
                students.forEach((studentName, idx) => {
                    area.appendChild(createStudentCard(age, classNum, className, idx, studentName));
                });
            }

            selectedStudent = null;
            document.getElementById("inputPanel").style.display = "none";
            document.getElementById("selectedStudentInfo").innerText = "아이를 선택해주세요.";
        }

        function showAgeGroup(age) {
            currentAge = age;
            currentClassNum = 1;
            const firstClass = AGE_GROUPS[age].classes[0];
            showClass(age, 1, firstClass.name);
        }

        function addStudent() {
            const className = AGE_GROUPS[currentAge].classes[currentClassNum - 1].name;
            const currentDb = getSavedNames(currentAge);
            if (!currentDb[currentClassNum]) currentDb[currentClassNum] = [];

            const newIndex = currentDb[currentClassNum].length;
            const defaultName = `새 원아 ${newIndex + 1}`;
            currentDb[currentClassNum].push(defaultName);
            saveNames(currentAge, currentDb);

            showClass(currentAge, currentClassNum, className);
            selectStudent(currentAge, currentClassNum, className, newIndex, defaultName);
        }

        function updateDisplay() {
            if (!selectedStudent) return;

            const dropOffLine =
                selectedStudent.dropOff && selectedStudent.dropOff !== "변경 없음"
                    ? `<br>▶ <strong>오늘 하원:</strong> ${selectedStudent.dropOff}`
                    : "";
            const medLine =
                selectedStudent.medType || selectedStudent.medTime
                    ? `<br>▶ <strong>투약:</strong> ${selectedStudent.medType || "-"} (${selectedStudent.medTime || "시간 미입력"})`
                    : "";
            const noticeLine = selectedStudent.todayNotice
                ? `<br>▶ <strong>오늘 알림:</strong> ${selectedStudent.todayNotice}`
                : "";
            const motherLine = selectedStudent.motherPhone
                ? `<br>▶ <strong>연락처(모):</strong> ${selectedStudent.motherPhone}`
                : "";
            const fatherLine = selectedStudent.fatherPhone
                ? `<br>▶ <strong>연락처(부):</strong> ${selectedStudent.fatherPhone}`
                : "";

            const photoHtml = selectedStudent.photo
                ? `<img class="info-photo" src="${selectedStudent.photo}" alt="원아 사진">`
                : "";

            document.getElementById("selectedStudentInfo").innerHTML =
                photoHtml +
                `▶ <strong>연령:</strong> ${selectedStudent.ageLabel}<br>` +
                `▶ <strong>반:</strong> ${selectedStudent.className}<br>` +
                `▶ <strong>이름:</strong> ${selectedStudent.name}<br>` +
                `▶ <strong>기본하원:</strong> ${selectedStudent.bus}` +
                motherLine +
                fatherLine +
                dropOffLine +
                medLine +
                noticeLine;
        }

        function savePermanentData() {
            if (!selectedStudent) return;

            const values = readFormValues();
            if (!values.name) {
                alert("이름을 입력해 주세요.");
                return;
            }

            const age = selectedStudent.age;
            const currentDb = getSavedNames(age);
            currentDb[selectedStudent.classNum][selectedStudent.index] = values.name;
            saveNames(age, currentDb);

            const existingInfo = getStudentInfo(age, selectedStudent.classNum, selectedStudent.index);
            localStorage.setItem(
                infoKey(age, selectedStudent.classNum, selectedStudent.index),
                JSON.stringify({
                    bus: values.bus,
                    motherPhone: values.motherPhone,
                    fatherPhone: values.fatherPhone,
                    classes: values.classes,
                    photo: existingInfo.photo || ""
                })
            );

            saveDailyRecord(age, selectedStudent.classNum, selectedStudent.index, {
                dropOff: values.dropOff,
                medType: values.medType,
                medTime: values.medTime,
                todayNotice: values.todayNotice
            });

            const savedAge = age;
            const savedClassNum = selectedStudent.classNum;
            const savedClassName = selectedStudent.className;
            const savedIndex = selectedStudent.index;
            const savedName = values.name;

            alert("저장되었습니다.");
            showClass(savedAge, savedClassNum, savedClassName);
            selectStudent(savedAge, savedClassNum, savedClassName, savedIndex, savedName);
        }

        function sendNotification() {
            if (!selectedStudent) return;

            const values = readFormValues();
            const parts = [
                `[${selectedStudent.ageLabel} · ${selectedStudent.className}] ${values.name || selectedStudent.name}`
            ];

            if (values.dropOff && values.dropOff !== "변경 없음") {
                parts.push(`하원: ${values.dropOff}`);
            }
            if (values.medType || values.medTime) {
                parts.push(`투약: ${values.medType || "-"} / ${values.medTime || "시간 미입력"}`);
            }
            if (values.todayNotice) {
                parts.push(`오늘 알림: ${values.todayNotice}`);
            }

            const filledClasses = values.classes.filter((c) => c.trim());
            if (filledClasses.length) {
                parts.push(`수업: ${filledClasses.join(", ")}`);
            }

            alert("실시간 알림이 전송되었습니다!\n\n" + parts.join("\n"));
        }

        document.getElementById("todayNoticeInput").addEventListener("input", () => {
            if (selectedStudent) {
                selectedStudent.todayNotice = document.getElementById("todayNoticeInput").value.trim();
                updateDisplay();
            }
        });

        window.onload = () => {
            if (!SpeechRecognitionAPI) {
                document.getElementById("recordBtn").disabled = true;
                document.getElementById("recordStatus").innerText = "음성 인식 미지원 브라우저입니다. (Chrome·Edge 권장)";
            }
            restorePreschoolRosters();
            showAgeGroup(5);
        };
    </script>
</body>
</html>
