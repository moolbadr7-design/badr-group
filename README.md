<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>بيانات التواصل والروابط الرسمية</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg-gradient: linear-gradient(135deg, #0f172a 0%, #1e293b 55%, #0f172a 100%);
      --card-bg: rgba(30, 41, 59, 0.85);
      --card-border: rgba(255, 255, 255, 0.1);
      --text-main: #f8fafc;
      --text-muted: #94a3b8;
      --whatsapp: #25d366;
      --whatsapp-dark: #16a34a;
      --facebook: #1877f2;
      --facebook-dark: #1d4ed8;
      --phone: #38bdf8;
      --transfer: #f59e0b;
      --btn-bg: rgba(15, 23, 42, 0.72);
      --btn-hover: rgba(51, 65, 85, 0.9);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: "Cairo", sans-serif;
      background: var(--bg-gradient);
      color: var(--text-main);
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: flex-start;
      padding: 32px 16px 56px;
    }

    .container {
      width: 100%;
      max-width: 520px;
      background: var(--card-bg);
      border: 1px solid var(--card-border);
      border-radius: 24px;
      padding: 28px 20px;
      box-shadow: 0 24px 60px rgba(0, 0, 0, 0.45);
      backdrop-filter: blur(14px);
    }

    .header {
      text-align: center;
      margin-bottom: 26px;
    }

    .badge {
      display: inline-block;
      background: rgba(56, 189, 248, 0.14);
      color: var(--phone);
      border: 1px solid rgba(56, 189, 248, 0.3);
      font-size: 12px;
      font-weight: 700;
      padding: 4px 12px;
      border-radius: 999px;
      margin-bottom: 10px;
    }

    h1 {
      font-size: 22px;
      font-weight: 800;
      margin-bottom: 6px;
    }

    .subtitle {
      font-size: 13.5px;
      color: var(--text-muted);
    }

    .section {
      margin-bottom: 22px;
    }

    .section-title {
      font-size: 14px;
      font-weight
