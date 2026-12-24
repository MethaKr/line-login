<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>ระบบสมาชิก</title>
  <style>
    *{box-sizing:border-box}body{margin:0;background:#f1f5f9;color:#172033;font-family:Arial,sans-serif}
    header{background:#fff;border-bottom:1px solid #e2e8f0;padding:14px 5%;display:flex;align-items:center;justify-content:space-between;gap:12px}
    main{max-width:900px;margin:28px auto;padding:0 16px}.card{background:#fff;border:1px solid #e2e8f0;border-radius:16px;padding:22px;margin-bottom:16px}
    .user{display:flex;align-items:center;gap:14px}.avatar{width:64px;height:64px;border-radius:50%;background:#e2e8f0;object-fit:cover}
    h1{font-size:21px;margin:0}h2{font-size:17px;margin-top:0}.muted{color:#64748b;font-size:13px;overflow-wrap:anywhere}
    .pill{display:inline-block;background:#dcfce7;color:#166534;padding:5px 10px;border-radius:99px;font-size:12px}
    button{border:0;border-radius:9px;padding:10px 15px;background:#0f172a;color:#fff;cursor:pointer}
    button.danger{background:#dc2626}.row{display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap}
    #error{color:#b91c1c}table{width:100%;border-collapse:collapse;font-size:13px}td,th{text-align:left;padding:10px;border-bottom:1px solid #e2e8f0}
    select{padding:7px;border:1px solid #cbd5e1;border-radius:7px}#adminPanel{display:none}
  </style>
</head>
<body>
<header>
  <strong>ระบบสมาชิก</strong>
  <button class="danger" id="logoutBtn">ออกจากระบบ</button>
</header>
<main>
  <section class="card">
    <div class="user">
      <img id="avatar" class="avatar" alt="รูปโปรไฟล์">
      <div><h1 id="name">กำลังโหลด...</h1><p class="muted" id="userId"></p><span class="pill" id="role"></span></div>
    </div>
  </section>
  <section class="card">
    <h2>ข้อมูลบัญชี</h2>
    <p>สถานะ: <strong>Active</strong></p>
    <p id="permissions" class="muted"></p>
    <p id="error"></p>
  </section>
  <section class="card" id="adminPanel">
    <div class="row"><h2>จัดการสมาชิก</h2><button id="reloadUsers">โหลดข้อมูลใหม่</button></div>
    <div style="overflow:auto"><table><thead><tr><th>สมาชิก</th><th>Role</th><th>Status</th><th>บันทึก</th></tr></thead><tbody id="usersBody"></tbody></table></div>
  </section>
</main>
<script>
  // ใส่ URL /exec ตัวเดียวกับใน index.html
  const API_URL = 'ใส่ URL Web App ที่ลงท้าย /exec';
  const SESSION_KEY = 'LINE_AUTH_SESSION_V1';
  const token = sessionStorage.getItem(SESSION_KEY) || '';
  const $ = id => document.getElementById(id);
  const goLogin = () => location.replace('index.html');

  async function call(action, ...args) {
    const res = await fetch(API_URL, {
      method: 'POST',
      body: JSON.stringify({ action, args })
    });
    const result = await res.json();
    if (!result.ok) throw new Error(result.error);
    return result.data;
  }

  const esc = v => String(v ?? '').replace(/[&<>"']/g,
    c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));

  async function loadUsers() {
    const users = await call('adminListUsers', token);
    const body = $('usersBody');
    body.innerHTML = '';
    users.forEach(u => {
      const tr = document.createElement('tr');
      tr.innerHTML =
        '<td>' + esc(u.displayName) + '<br><small>' + esc(u.userId) + '</small></td>' +
        '<td><select class="role"><option>admin</option><option>staff</option><option>repair</option><option>viewer</option></select></td>' +
        '<td><select class="status"><option>Active</option><option>Disabled</option></select></td>' +
        '<td><button>บันทึก</button></td>';
      tr.querySelector('.role').value = u.role;
      tr.querySelector('.status').value = u.status;
      tr.querySelector('button').addEventListener('click', async () => {
        try {
          await call('adminUpdateUser', token, u.userId,
            tr.querySelector('.role').value, tr.querySelector('.status').value);
          alert('บันทึกสิทธิ์สำเร็จ');
          await loadUsers();
        } catch (e) { alert(e.message); }
      });
      body.appendChild(tr);
    });
  }

  async function load() {
    if (!token) return goLogin();
    try {
      const { user, permissions } = await call('authGetProfile', token);
      $('name').textContent = user.displayName;
      $('userId').textContent = user.userId;
      $('role').textContent = 'Role: ' + user.role;
      $('permissions').textContent = 'Permissions: ' + permissions.join(', ');
      if (user.pictureUrl) $('avatar').src = user.pictureUrl;
      if (user.role === 'admin') {
        $('adminPanel').style.display = 'block';
        await loadUsers();
      }
    } catch (e) {
      $('name').textContent = 'โหลดข้อมูลไม่สำเร็จ';
      $('error').textContent = e.message;
    }
  }

  $('reloadUsers').addEventListener('click', () => loadUsers().catch(e => alert(e.message)));
  $('logoutBtn').addEventListener('click', async () => {
    try { await call('authLogout', token); } catch (e) {}
    sessionStorage.removeItem(SESSION_KEY);
    goLogin();
  });
  load();
</script>
</body>
</html>
