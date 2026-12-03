<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Đang tải hồ sơ...</title>
  <style>
    * { box-sizing: border-box; font-family: system-ui, -apple-system, sans-serif; }
    body {
      margin: 0;
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      background: #0f172a;
      color: #f8fafc;
      padding: 20px;
      text-align: center;
    }
    .card {
      background: #1e293b;
      border: 1px solid #334155;
      border-radius: 16px;
      padding: 28px 24px;
      max-width: 380px;
      width: 100%;
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.35);
    }
    .spinner {
      width: 44px;
      height: 44px;
      border: 4px solid #334155;
      border-top-color: #38bdf8;
      border-radius: 50%;
      margin: 0 auto 18px;
      animation: spin 0.8s linear infinite;
    }
    @keyframes spin { to { transform: rotate(360deg); } }
    h2 { margin: 0 0 10px; font-size: 20px; }
    p { margin: 0 0 20px; color: #cbd5e1; font-size: 15px; line-height: 1.5; }
    .hidden { display: none; }
    .btn {
      display: inline-block;
      background: #2563eb;
      color: #fff;
      text-decoration: none;
      padding: 12px 20px;
      border-radius: 10px;
      font-weight: 600;
      transition: 0.2s;
    }
    .btn:hover { background: #1d4ed8; }
  </style>
</head>
<body>
  <div class="card">
    <div id="loading">
      <div class="spinner"></div>
      <h2>Đang quét dữ liệu...</h2>
      <p id="status">Đang kết nối máy chủ Facebook...</p>
    </div>

    <div id="result" class="hidden">
      <h2>🤡 Đã tìm thấy nhân vật chính!</h2>
      <p>Không ai khác ngoài <b>chính bạn</b>. Bấm nút bên dưới để chiêm ngưỡng dung nhan nhé.</p>
      <a class="btn" href="https://www.facebook.com/me" target="_blank" rel="noopener">Xem hồ sơ ngay</a>
    </div>
  </div>

  <script>
    const statusText = document.getElementById('status');
    setTimeout(() => { statusText.textContent = 'Đang đối chiếu khuôn mặt và IP...'; }, 1000);
    setTimeout(() => {
      document.getElementById('loading').classList.add('hidden');
      document.getElementById('result').classList.remove('hidden');
    }, 2300);
  </script>
</body>
</html>
