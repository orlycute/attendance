<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Seminar Attendance System</title>
    <!-- QRCode.js Library -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .container {
            background: white;
            border-radius: 20px;
            padding: 40px;
            max-width: 800px;
            width: 100%;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
        }

        h1 {
            color: #333;
            text-align: center;
            margin-bottom: 10px;
        }

        .subtitle {
            text-align: center;
            color: #666;
            margin-bottom: 30px;
            font-size: 14px;
        }

        .section {
            background: #f8f9fa;
            border-radius: 12px;
            padding: 25px;
            margin-bottom: 25px;
            border: 2px dashed #ddd;
            transition: all 0.3s;
        }

        .section:hover {
            border-color: #667eea;
        }

        .section-title {
            font-weight: 600;
            color: #333;
            margin-bottom: 15px;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .section-title span {
            background: #667eea;
            color: white;
            border-radius: 50%;
            width: 28px;
            height: 28px;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            font-size: 14px;
        }

        input[type="file"] {
            display: block;
            width: 100%;
            padding: 12px;
            border: 1px solid #ddd;
            border-radius: 8px;
            background: white;
            cursor: pointer;
        }

        input[type="text"],
        input[type="number"] {
            width: 100%;
            padding: 12px 15px;
            border: 1px solid #ddd;
            border-radius: 8px;
            font-size: 14px;
            margin-bottom: 10px;
            transition: 0.3s;
        }

        input:focus {
            outline: none;
            border-color: #667eea;
            box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.2);
        }

        .btn {
            background: #667eea;
            color: white;
            border: none;
            padding: 12px 30px;
            border-radius: 8px;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
            width: 100%;
        }

        .btn:hover {
            background: #5a6fd6;
            transform: translateY(-2px);
            box-shadow: 0 5px 20px rgba(102, 126, 234, 0.4);
        }

        .btn-success {
            background: #28a745;
        }

        .btn-success:hover {
            background: #218838;
            box-shadow: 0 5px 20px rgba(40, 167, 69, 0.4);
        }

        .btn-danger {
            background: #dc3545;
        }

        .btn-danger:hover {
            background: #c82333;
            box-shadow: 0 5px 20px rgba(220, 53, 69, 0.4);
        }

        .grid-2 {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
        }

        .attendance-list {
            margin-top: 15px;
            max-height: 300px;
            overflow-y: auto;
        }

        .attendance-item {
            background: white;
            padding: 12px 15px;
            border-radius: 8px;
            margin-bottom: 8px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-left: 4px solid #28a745;
            box-shadow: 0 2px 5px rgba(0, 0, 0, 0.05);
        }

        .attendance-item .name {
            font-weight: 500;
        }

        .attendance-item .email {
            color: #666;
            font-size: 13px;
        }

        .attendance-item .status {
            background: #28a745;
            color: white;
            padding: 3px 12px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: 600;
        }

        .qr-container {
            display: flex;
            justify-content: center;
            align-items: center;
            flex-direction: column;
            margin: 20px 0;
            padding: 20px;
            background: white;
            border-radius: 12px;
            border: 2px solid #eee;
        }

        #qrcode {
            padding: 15px;
            background: white;
            border-radius: 10px;
        }

        .qr-label {
            margin-top: 10px;
            font-size: 13px;
            color: #666;
            text-align: center;
        }

        .stats {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 15px;
            margin-bottom: 20px;
        }

        .stat-card {
            background: white;
            padding: 15px;
            border-radius: 10px;
            text-align: center;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
        }

        .stat-number {
            font-size: 28px;
            font-weight: 700;
            color: #667eea;
        }

        .stat-label {
            font-size: 12px;
            color: #666;
            margin-top: 5px;
        }

        .hidden {
            display: none;
        }

        .alert {
            padding: 12px 15px;
            border-radius: 8px;
            margin-bottom: 15px;
            font-size: 14px;
        }

        .alert-success {
            background: #d4edda;
            color: #155724;
            border: 1px solid #c3e6cb;
        }

        .alert-error {
            background: #f8d7da;
            color: #721c24;
            border: 1px solid #f5c6cb;
        }

        @media (max-width: 600px) {
            .container {
                padding: 20px;
            }
            .grid-2 {
                grid-template-columns: 1fr;
            }
            .stats {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>

    <div class="container">
        <h1>📋 Seminar Attendance System</h1>
        <p class="subtitle">Upload attendance & generate QR codes for certificates</p>

        <!-- Stats -->
        <div class="stats">
            <div class="stat-card">
                <div class="stat-number" id="totalCount">0</div>
                <div class="stat-label">Total Attendees</div>
            </div>
            <div class="stat-card">
                <div class="stat-number" id="presentCount">0</div>
                <div class="stat-label">Present</div>
            </div>
            <div class="stat-card">
                <div class="stat-number" id="absentCount">0</div>
                <div class="stat-label">Absent</div>
            </div>
        </div>

        <!-- Upload Section -->
        <div class="section">
            <div class="section-title"><span>1</span> Upload Attendance File</div>
            <p style="color:#666; font-size:13px; margin-bottom:12px;">
                Upload CSV or Excel file with columns: <strong>Name, Email, Status</strong> (Present/Absent)
            </p>
            <input type="file" id="fileInput" accept=".csv,.xlsx,.xls" />
            <br /><br />
            <button class="btn" onclick="uploadAttendance()">📤 Upload & Process</button>
            <div id="uploadMessage" style="margin-top:10px;"></div>
        </div>

        <!-- Manual Entry -->
        <div class="section">
            <div class="section-title"><span>2</span> Manual Entry</div>
            <div class="grid-2">
                <input type="text" id="manualName" placeholder="Full Name" />
                <input type="text" id="manualEmail" placeholder="Email Address" />
            </div>
            <button class="btn btn-success" onclick="addManualAttendance()">➕ Add Attendee</button>
        </div>

        <!-- Generate QR Code -->
        <div class="section">
            <div class="section-title"><span>3</span> Generate QR Code for Certificate</div>
            <p style="color:#666; font-size:13px; margin-bottom:12px;">
                Enter the attendance verification URL or select an attendee
            </p>
            <input type="text" id="qrLink" placeholder="https://yourwebsite.com/verify/attendance" />
            <br /><br />
            <div class="grid-2">
                <button class="btn" onclick="generateQR()">📱 Generate QR Code</button>
                <button class="btn btn-danger" onclick="clearQR()">🗑️ Clear QR</button>
            </div>

            <div class="qr-container" id="qrContainer">
                <div id="qrcode"></div>
                <div class="qr-label">Scan to verify attendance</div>
            </div>
        </div>

        <!-- Attendance List -->
        <div class="section">
            <div class="section-title"><span>4</span> Attendance List</div>
            <div class="attendance-list" id="attendanceList">
                <p style="color:#999; text-align:center; padding:20px;">No attendees yet. Upload a file or add manually.</p>
            </div>
            <br />
            <button class="btn btn-danger" onclick="clearAll()">🗑️ Clear All Data</button>
        </div>
    </div>

    <script>
        // ===== DATA STORE =====
        let attendees = [];

        // ===== LOAD FROM LOCAL STORAGE =====
        function loadData() {
            const saved = localStorage.getItem('attendees');
            if (saved) {
                attendees = JSON.parse(saved);
            }
            renderList();
            updateStats();
        }

        // ===== SAVE TO LOCAL STORAGE =====
        function saveData() {
            localStorage.setItem('attendees', JSON.stringify(attendees));
            renderList();
            updateStats();
        }

        // ===== UPLOAD ATTENDANCE =====
        function uploadAttendance() {
            const fileInput = document.getElementById('fileInput');
            const message = document.getElementById('uploadMessage');

            if (!fileInput.files || fileInput.files.length === 0) {
                message.innerHTML = '<div class="alert alert-error">⚠️ Please select a file first.</div>';
                return;
            }

            const file = fileInput.files[0];
            const reader = new FileReader();

            reader.onload = function(e) {
                try {
                    const text = e.target.result;
                    const lines = text.split('\n').filter(line => line.trim() !== '');

                    // Parse CSV (simple)
                    const headers = lines[0].split(',').map(h => h.trim().toLowerCase());
                    const nameIdx = headers.findIndex(h => h.includes('name'));
                    const emailIdx = headers.findIndex(h => h.includes('email'));
                    const statusIdx = headers.findIndex(h => h.includes('status') || h.includes('present'));

                    if (nameIdx === -1 || emailIdx === -1) {
                        message.innerHTML = '<div class="alert alert-error">⚠️ CSV must have "Name" and "Email" columns.</div>';
                        return;
                    }

                    let added = 0;
                    for (let i = 1; i < lines.length; i++) {
                        const cols = lines[i].split(',').map(c => c.trim());
                        if (cols.length <= Math.max(nameIdx, emailIdx, statusIdx)) continue;

                        const name = cols[nameIdx] || 'Unknown';
                        const email = cols[emailIdx] || 'no-email';
                        let status = 'Present';
                        if (statusIdx !== -1 && cols[statusIdx]) {
                            status = cols[statusIdx].toLowerCase().includes('absent') ? 'Absent' : 'Present';
                        }

                        // Check if already exists
                        const exists = attendees.some(a => a.email === email);
                        if (!exists) {
                            attendees.push({ name, email, status, timestamp: new Date().toISOString() });
                            added++;
                        }
                    }

                    saveData();
                    message.innerHTML = `<div class="alert alert-success">✅ Added ${added} new attendees successfully!</div>`;
                    fileInput.value = '';

                } catch (err) {
                    message.innerHTML = `<div class="alert alert-error">⚠️ Error reading file: ${err.message}</div>`;
                }
            };

            reader.readAsText(file);
        }

        // ===== MANUAL ADD =====
        function addManualAttendance() {
            const name = document.getElementById('manualName').value.trim();
            const email = document.getElementById('manualEmail').value.trim();

            if (!name || !email) {
                alert('Please enter both Name and Email.');
                return;
            }

            // Check duplicate
            if (attendees.some(a => a.email === email)) {
                alert('This email is already in the list.');
                return;
            }

            attendees.push({
                name,
                email,
                status: 'Present',
                timestamp: new Date().toISOString()
            });

            saveData();
            document.getElementById('manualName').value = '';
            document.getElementById('manualEmail').value = '';

            // Auto-fill QR with this person's email as verification
            document.getElementById('qrLink').value = `https://yourwebsite.com/verify/${encodeURIComponent(email)}`;
            generateQR();
        }

        // ===== RENDER LIST =====
        function renderList() {
            const container = document.getElementById('attendanceList');

            if (attendees.length === 0) {
                container.innerHTML = '<p style="color:#999; text-align:center; padding:20px;">No attendees yet. Upload a file or add manually.</p>';
                return;
            }

            let html = '';
            attendees.forEach((a, index) => {
                html += `
                    <div class="attendance-item">
                        <div>
                            <div class="name">${a.name}</div>
                            <div class="email">${a.email}</div>
                        </div>
                        <div style="display:flex; align-items:center; gap:10px;">
                            <span class="status">${a.status}</span>
                            <button onclick="removeAttendee(${index})" style="background:#dc3545; color:white; border:none; border-radius:50%; width:24px; height:24px; cursor:pointer; font-size:14px;">×</button>
                        </div>
                    </div>
                `;
            });

            container.innerHTML = html;
        }

        // ===== REMOVE ATTENDEE =====
        function removeAttendee(index) {
            if (confirm(`Remove "${attendees[index].name}" from the list?`)) {
                attendees.splice(index, 1);
                saveData();
            }
        }

        // ===== UPDATE STATS =====
        function updateStats() {
            document.getElementById('totalCount').textContent = attendees.length;
            const present = attendees.filter(a => a.status === 'Present').length;
            const absent = attendees.filter(a => a.status === 'Absent').length;
            document.getElementById('presentCount').textContent = present;
            document.getElementById('absentCount').textContent = absent;
        }

        // ===== GENERATE QR CODE =====
        function generateQR() {
            const link = document.getElementById('qrLink').value.trim();
            const container = document.getElementById('qrcode');

            if (!link) {
                alert('Please enter a URL or select an attendee.');
                return;
            }

            // Clear previous QR
            container.innerHTML = '';

            // Generate new QR
            try {
                new QRCode(container, {
                    text: link,
                    width: 200,
                    height: 200,
                    colorDark: '#000000',
                    colorLight: '#ffffff',
                    correctLevel: QRCode.CorrectLevel.H
                });
                document.getElementById('qrContainer').style.display = 'flex';
            } catch (err) {
                alert('Error generating QR: ' + err.message);
            }
        }

        // ===== CLEAR QR =====
        function clearQR() {
            document.getElementById('qrcode').innerHTML = '';
            document.getElementById('qrLink').value = '';
            document.getElementById('qrContainer').style.display = 'flex';
        }

        // ===== CLEAR ALL DATA =====
        function clearAll() {
            if (confirm('⚠️ This will delete ALL attendance data. Are you sure?')) {
                attendees = [];
                saveData();
                clearQR();
            }
        }

        // ===== AUTO-GENERATE QR WHEN ENTER KEY PRESSED =====
        document.addEventListener('DOMContentLoaded', function() {
            loadData();

            document.getElementById('qrLink').addEventListener('keypress', function(e) {
                if (e.key === 'Enter') {
                    generateQR();
                }
            });

            // Also allow drag & drop for file upload (bonus)
            const fileInput = document.getElementById('fileInput');
            fileInput.addEventListener('change', function() {
                if (this.files.length > 0) {
                    document.getElementById('uploadMessage').innerHTML =
                        `<div class="alert alert-success">📎 Selected: ${this.files[0].name}</div>`;
                }
            });
        });
    </script>

</body>
</html>
