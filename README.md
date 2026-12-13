# AIRE-WEP
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AIRA BLE Monitor</title>
<style>
  * { box-sizing: border-box; font-family: system-ui, -apple-system, sans-serif; }
  body { margin: 0; padding: 16px; background: #0f172a; color: #f8fafc; }
  .header { text-align: center; padding: 10px 0 18px; border-bottom: 1px solid #1e293b; margin-bottom: 18px; }
  .header h1 { margin: 0; font-size: 24px; color: #38bdf8; }
  .header p { margin: 6px 0 0; font-size: 13px; color: #94a3b8; }
  .btn-connect {
    margin-top: 12px; padding: 12px 24px; font-size: 16px; font-weight: 700;
    background: #0284c7; color: #fff; border: none; border-radius: 12px; cursor: pointer;
  }
  .btn-connect.connected { background: #16a34a; }
  .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 14px; max-width: 900px; margin: auto; }
  .card { background: #1e293b; border-radius: 14px; padding: 18px; border: 1px solid #334155; }
  .card-title { font-size: 14px; color: #94a3b8; margin-bottom: 8px; display: flex; justify-content: space-between; }
  .value { font-size: 30px; font-weight: 700; margin: 4px 0; color: #ffffff; }
  .badge { display: inline-block; padding: 4px 12px; border-radius: 20px; font-size: 13px; font-weight: 600; margin-top: 6px; }
  .ok { background: rgba(34,197,94,0.18); color: #4ade80; }
  .warn { background: rgba(250,204,21,0.18); color: #facc15; }
  .danger { background: rgba(248,113,113,0.18); color: #f87171; }
  .info { background: rgba(56,189,248,0.18); color: #38bdf8; }
  .note { display: block; margin-top: 8px; font-size: 12px; color: #94a3b8; }
  .sub-row { margin-top: 10px; padding-top: 10px; border-top: 1px solid #334155; font-size: 14px; color: #cbd5e1; display: flex; justify-content: space-between; }
</style>
</head>
<body>
  <div class="header">
    <h1>AIRA HEALTH MONITOR</h1>
    <p>اتصال مباشر عبر البلوتوث (BLE) — الإنترنت يعمل بشكل طبيعي</p>
    <button id="connectBtn" class="btn-connect" onclick="connectBLE()">🔵 اتصال بالجهاز (AIRA-Pod)</button>
  </div>

  <div class="grid">
    <div class="card">
      <div class="card-title"><span>❤️ نبضات القلب</span><span>BPM</span></div>
      <div class="value" id="hrVal">--</div>
      <span class="badge warn" id="hrStatus">في انتظار الاتصال</span>
    </div>
    <div class="card">
      <div class="card-title"><span>🩸 نسبة الأكسجين</span><span>SpO2</span></div>
      <div class="value" id="spo2Val">--</div>
      <span class="badge warn" id="spo2Status">في انتظار الاتصال</span>
    </div>
    <div class="card">
      <div class="card-title"><span>🏃 حالة الحركة</span><span>MPU6050</span></div>
      <div class="value" style="font-size:26px" id="motionVal">--</div>
      <span class="badge info" id="motionBadge">--</span>
    </div>
    <div class="card">
      <div class="card-title"><span>😴 جودة النوم</span><span>Sleep Score</span></div>
      <div class="value" style="font-size:24px" id="sleepVal">--</div>
      <span class="badge info" id="sleepStatus">في انتظار الاتصال</span>
      <span class="note" id="sleepNote">* تظهر النتيجة الدقيقة بعد إتمام 7 ساعات ارتداء</span>
    </div>
    <div class="card" style="grid-column: 1 / -1;">
      <div class="card-title"><span>🫁 جودة التنفس وصوت الصدر (المايك اللاسلكي)</span><span>INMP441</span></div>
      <div class="value" style="font-size:24px" id="respVal">--</div>
      <span class="badge warn" id="soundStatus">--</span>
      <div class="sub-row">
        <span>التردد الصوتي: <strong id="freqVal">-- Hz</strong></span>
        <span>حالة اللغوشة / الصفير: <strong id="noiseFlag">--</strong></span>
      </div>
    </div>
  </div>

<script>
const SERVICE_UUID = "4fafc201-1fb5-459e-8fcc-c5c9c331914b";
const CHAR_UUID    = "beb5483e-36e1-4688-b7f5-ea07361b26a8";

const REQUIRED_SLEEP_MS = 7 * 60 * 60 * 1000; // 7 ساعات بالمللي ثانية
let sessionStartTime = null;

async function connectBLE() {
  try {
    const device = await navigator.bluetooth.requestDevice({
      filters: [{ name: "AIRA-Pod" }],
      optionalServices: [SERVICE_UUID]
    });

    const btn = document.getElementById("connectBtn");
    btn.innerText = "⏳ جاري الربط...";

    const server = await device.gatt.connect();
    const service = await server.getPrimaryService(SERVICE_UUID);
    const char = await service.getCharacteristic(CHAR_UUID);

    sessionStartTime = Date.now();
    await char.startNotifications();
    char.addEventListener("characteristicvaluechanged", handleData);

    btn.innerText = "✅ متصل بـ AIRA-Pod";
    btn.classList.add("connected");

    device.addEventListener("gattserverdisconnected", () => {
      btn.innerText = "🔵 إعادة الاتصال بالجهاز";
      btn.classList.remove("connected");
      sessionStartTime = null;
    });
  } catch (err) {
    alert("تأكد من تفعيل البلوتوث والموقع (GPS) على الموبايل ثم أعد المحاولة.");
  }
}

function setBadge(id, text, cls) {
  const el = document.getElementById(id);
  el.innerText = text;
  el.className = "badge " + cls;
}

function formatRemaining(ms) {
  const totalSec = Math.ceil(ms / 1000);
  const h = Math.floor(totalSec / 3600);
  const m = Math.floor((totalSec % 3600) / 60);
  return `${h} ساعة و ${m} دقيقة`;
}

function handleData(event) {
  const text = new TextDecoder().decode(event.target.value);
  const [hr, spo2, motionCode, sleep, micOnline, micStatus, freq] = text.split(",").map(Number);

  // 1. النبض
  if (hr < 0) {
    document.getElementById("hrVal").innerText = "--";
    setBadge("hrStatus", "ضع إصبعك على الحساس", "warn");
  } else if (hr === 0) {
    document.getElementById("hrVal").innerText = "...";
    setBadge("hrStatus", "جاري الحساب (3 ثواني)", "warn");
  } else {
    document.getElementById("hrVal").innerText = hr + " BPM";
    if (hr < 60) setBadge("hrStatus", "بطيء (Bradycardia)", "warn");
    else if (hr <= 100) setBadge("hrStatus", "طبيعي (Normal)", "ok");
    else setBadge("hrStatus", "مرتفع (Tachycardia)", "danger");
  }

  // 2. الأكسجين
  if (spo2 < 0) {
    document.getElementById("spo2Val").innerText = "--";
    setBadge("spo2Status", "في انتظار الإصبع", "warn");
  } else {
    document.getElementById("spo2Val").innerText = spo2 + "%";
    if (spo2 >= 95) setBadge("spo2Status", "ممتاز / طبيعي", "ok");
    else if (spo2 >= 90) setBadge("spo2Status", "منخفض نسبياً", "warn");
    else setBadge("spo2Status", "نقص أكسجين (خطر)", "danger");
  }

  // 3. الحركة (محايدة بدون ألوان تحذيرية)
  if (motionCode < 0) {
    document.getElementById("motionVal").innerText = "غير متصل";
    setBadge("motionBadge", "راجع التوصيل", "info");
  } else if (motionCode === 0) {
    document.getElementById("motionVal").innerText = "واقف";
    setBadge("motionBadge", "Standing / Resting", "info");
  } else if (motionCode === 1) {
    document.getElementById("motionVal").innerText = "ماشي";
    setBadge("motionBadge", "Walking", "info");
  } else {
    document.getElementById("motionVal").innerText = "جاري";
    setBadge("motionBadge", "Running", "info");
  }

  // 4. جودة النوم (محجوبة حتى مرور 7 ساعات)
  const elapsed = sessionStartTime ? (Date.now() - sessionStartTime) : 0;
  if (elapsed < REQUIRED_SLEEP_MS) {
    const remaining = REQUIRED_SLEEP_MS - elapsed;
    document.getElementById("sleepVal").innerText = "قيد التجميع...";
    setBadge("sleepStatus", "غير مكتمل (تحتاج 7 ساعات)", "info");
    document.getElementById("sleepNote").innerText = "المتبقي لإظهار التقييم الدقيق: " + formatRemaining(remaining);
  } else {
    document.getElementById("sleepVal").style.fontSize = "30px";
    document.getElementById("sleepVal").innerText = sleep + "%";
    document.getElementById("sleepNote").innerText = "✅ اكتملت دورة الـ 7 ساعات بنجاح";
    if (sleep >= 85) setBadge("sleepStatus", "نوم عميق ومستقر", "ok");
    else if (sleep >= 65) setBadge("sleepStatus", "نوم خفيف / حركة بسيطة", "warn");
    else setBadge("sleepStatus", "نوم متقطع / حركة كثيرة", "danger");
  }

  // 5. التنفس والمايك
  if (micOnline === 0) {
    document.getElementById("respVal").innerText = "جاري الاتصال بالمايك...";
    setBadge("soundStatus", "غير متصل", "warn");
    document.getElementById("freqVal").innerText = "-- Hz";
    document.getElementById("noiseFlag").innerText = "--";
  } else {
    document.getElementById("freqVal").innerText = freq + " Hz";
    if (micStatus === 0) {
      document.getElementById("respVal").innerText = "جيد / منتظم (98%)";
      setBadge("soundStatus", "صافي (طبيعي)", "ok");
      document.getElementById("noiseFlag").innerText = "لا يوجد لغوشة";
    } else if (micStatus === 1) {
      document.getElementById("respVal").innerText = "ضيق تنفس (65%)";
      setBadge("soundStatus", "تنبيه: صفير (Wheezing)", "danger");
      document.getElementById("noiseFlag").innerText = "يوجد صفير";
    } else {
      document.getElementById("respVal").innerText = "عدم انتظام (70%)";
      setBadge("soundStatus", "تنبيه: لغوشة (Crackles)", "warn");
      document.getElementById("noiseFlag").innerText = "يوجد لغوشة";
    }
  }
}
</script>
</body>
</html>
