# recordtimeforw
<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <title>Professional Time Tracker 2.0</title>
    <style>
        :root { --p: #2563eb; --s: #16a34a; --d: #dc2626; --bg: #f1f5f9; }
        body { font-family: 'Chakra Petch', sans-serif; background: var(--bg); padding: 20px; line-height: 1.6; }
        .container { max-width: 900px; margin: 0 auto; }
        
        /* Input & Card */
        .card { background: white; padding: 20px; border-radius: 12px; box-shadow: 0 2px 10px rgba(0,0,0,0.05); margin-bottom: 20px; }
        .input-group { display: flex; gap: 10px; }
        input { flex: 1; padding: 12px; border: 1px solid #ddd; border-radius: 8px; font-size: 16px; }
        
        /* Task & Sessions */
        .task-item { border-left: 6px solid #cbd5e1; margin-bottom: 15px; }
        .task-item.active { border-left-color: var(--p); background: #f0f7ff; }
        .task-header { display: flex; justify-content: space-between; align-items: center; padding: 10px 15px; font-weight: bold; }
        
        .session-list { font-size: 0.85rem; background: #fafafa; padding: 10px; border-radius: 0 0 8px 8px; }
        .session-row { display: grid; grid-template-columns: 2fr 1fr 1fr; padding: 4px 10px; border-bottom: 1px dashed #eee; color: #666; }
        
        /* UI Components */
        .badge { background: #e2e8f0; padding: 2px 8px; border-radius: 4px; font-family: monospace; }
        .btn { cursor: pointer; border: none; border-radius: 6px; padding: 10px 20px; font-weight: bold; transition: 0.2s; }
        .btn-p { background: var(--p); color: white; }
        .btn-s { background: var(--s); color: white; }
        .btn-d { background: var(--d); color: white; }
        .btn-stop { background: #64748b; color: white; }

        table { width: 100%; border-collapse: collapse; background: white; border-radius: 12px; overflow: hidden; }
        th, td { padding: 15px; text-align: left; border-bottom: 1px solid #eee; }
        th { background: #f8fafc; }
        .total-highlight { font-size: 1.2rem; color: var(--p); font-weight: bold; }
    </style>
</head>
<body>

<div class="container">
    <h2>⏱️ Time Tracker 2.0 (Session-Based)</h2>
    
    <div class="card">
        <div class="input-group">
            <input type="text" id="taskInput" placeholder="ใส่ชื่องาน เช่น ยื่นคำขอ...">
            <button class="btn btn-p" onclick="addTask()">+ เริ่มงาน</button>
        </div>
    </div>

    <div id="taskList"></div>

    <div class="card">
        <h3>📊 สรุปเวลารายละเอียดงาน</h3>
        <table>
            <thead>
                <tr>
                    <th>ชื่องาน</th>
                    <th>ช่วงเวลาแต่ละ Session (และผลรวมชม.)</th>
                    <th style="width: 120px;">รวมทั้งหมด</th>
                </tr>
            </thead>
            <tbody id="summaryTable"></tbody>
        </table>
    </div>
</div>

<script>
    let tasks = JSON.parse(localStorage.getItem('tasks_v2')) || [];
    let timerInterval;

    function addTask() {
        const input = document.getElementById('taskInput');
        if (!input.value.trim()) return;

        stopCurrentActive();
        
        const newTask = {
            id: Date.now(),
            name: input.value,
            sessions: [{ start: Date.now(), end: null }],
            isActive: true
        };

        tasks.unshift(newTask);
        save();
    }

    function stopCurrentActive() {
        tasks.forEach(t => {
            if (t.isActive) {
                const lastSession = t.sessions[t.sessions.length - 1];
                if (!lastSession.end) lastSession.end = Date.now();
                t.isActive = false;
            }
        });
    }

    function toggleTask(id) {
        const task = tasks.find(t => t.id === id);
        if (task.isActive) {
            const lastSession = task.sessions[task.sessions.length - 1];
            lastSession.end = Date.now();
            task.isActive = false;
        } else {
            stopCurrentActive();
            task.sessions.push({ start: Date.now(), end: null });
            task.isActive = true;
        }
        save();
    }

    function deleteTask(id) {
        if(confirm('ลบงานนี้?')) {
            tasks = tasks.filter(t => t.id !== id);
            save();
        }
    }

    // --- การคำนวณหัวใจหลัก ---
    function calcHours(start, end) {
        const stopTime = end || Date.now();
        const diffMs = stopTime - start;
        const hours = diffMs / (1000 * 60 * 60);
        return hours.toFixed(2); // ให้ผลลัพธ์เป็น 0.50, 1.25 เป็นต้น
    }

    function formatTime(ts) {
        if (!ts) return "กำลังทำ...";
        return new Date(ts).toLocaleTimeString('th-TH', { hour: '2-digit', minute: '2-digit' });
    }

    function render() {
        const list = document.getElementById('taskList');
        const summary = document.getElementById('summaryTable');
        list.innerHTML = '';
        summary.innerHTML = '';

        tasks.forEach(task => {
            let taskTotalHours = 0;
            let sessionHtml = '';

            task.sessions.forEach(s => {
                const h = parseFloat(calcHours(s.start, s.end));
                taskTotalHours += h;
                sessionHtml += `
                    <div class="session-row">
                        <span>🕒 ${formatTime(s.start)} - ${formatTime(s.end)}</span>
                        <span>= ${h.toFixed(2)} ชม.</span>
                    </div>`;
            });

            // ส่วนบน: Task List
            const item = document.createElement('div');
            item.className = `card task-item ${task.isActive ? 'active' : ''}`;
            item.innerHTML = `
                <div class="task-header">
                    <span>${task.name} ${task.isActive ? '🔴' : ''}</span>
                    <div>
                        <span class="badge">${taskTotalHours.toFixed(2)} ชม.</span>
                        <button class="btn ${task.isActive ? 'btn-stop' : 'btn-s'}" onclick="toggleTask(${task.id})">
                            ${task.isActive ? 'หยุด' : 'เริ่มต่อ'}
                        </button>
                        <button class="btn-d btn" onclick="deleteTask(${task.id})">ลบ</button>
                    </div>
                </div>
                <div class="session-list">${sessionHtml}</div>
            `;
            list.appendChild(item);

            // ส่วนล่าง: ตารางสรุป
            const row = document.createElement('tr');
            row.innerHTML = `
                <td><strong>${task.name}</strong></td>
                <td style="font-size: 0.85rem; color: #666;">${sessionHtml}</td>
                <td class="total-highlight">${taskTotalHours.toFixed(2)} ชม.</td>
            `;
            summary.appendChild(row);
        });
    }

    function save() {
        localStorage.setItem('tasks_v2', JSON.stringify(tasks));
        render();
    }

    // อัปเดตเวลาสดๆ บนหน้าจอ
    setInterval(() => {
        if (tasks.some(t => t.isActive)) render();
    }, 30000); // อัปเดตทุก 30 วินาทีเพื่อความแม่นยำของทศนิยม

    render();
</script>

</body>
</html>
