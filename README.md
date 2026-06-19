<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <title>الأمن المعبقي</title>
    <style>
        body { background-color: #000; color: #0f0; font-family: monospace; padding: 10px; }
        #chat-box { height: 300px; border: 1px solid #0f0; margin-bottom: 10px; overflow-y: scroll; padding: 10px; }
        input { width: 100%; padding: 10px; background: #000; color: #0f0; border: 1px solid #0f0; box-sizing: border-box; }
        button { width: 100%; padding: 10px; background: #0f0; color: #000; border: none; font-weight: bold; cursor: pointer; margin-top: 5px; }
    </style>
</head>
<body>

    <h3>نظام الأمن المعبقي - الإصدار الذكي</h3>
    <div id="chat-box"></div>
    <input type="text" id="userMsg" placeholder="اكتب أي شيء وسأرد عليك...">
    <button onclick="smartReply()">إرسال</button>

<script>
function smartReply() {
    let input = document.getElementById('userMsg').value;
    let chat = document.getElementById('chat-box');
    if(input.trim() === "") return;
    
    chat.innerHTML += "<p>أنت: " + input + "</p>";
    
    let reply = "جاري تحليل: " + input + "... النظام المعبقي يعمل الآن لحماية بياناتك!";
    if(input.includes("السلام")) reply = "وعليكم السلام ورحمة الله! كيف أساعدك اليوم؟";
    if(input.includes("شكرا")) reply = "العفو، أنا في خدمتك دائماً.";

    chat.innerHTML += "<p style='color: white;'>التطبيق: " + reply + "</p>";
    document.getElementById('userMsg').value = "";
    chat.scrollTop = chat.scrollHeight;
}
</script>
</body>
</html>

Cyber Security System Project
