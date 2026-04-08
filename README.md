# Followtunis
Folo
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=yes">
    <title>واجهة محادثة - نموذج واتساب</title>
    <!-- Font Awesome للأيقونات -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #e5ddd5;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            direction: rtl;
            padding: 8px;
        }

        .chat-container {
            width: 100%;
            max-width: 400px;
            background-color: #efeae2;
            border-radius: 12px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
            overflow: hidden;
            display: flex;
            flex-direction: column;
            height: 700px;
            max-height: 90vh;
        }

        /* شريط العنوان */
        .chat-header {
            background-color: #075e54;
            color: white;
            padding: 12px 16px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            box-shadow: 0 1px 3px rgba(0, 0, 0, 0.2);
        }

        .header-left {
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .back-btn, .menu-btn {
            background: none;
            border: none;
            color: white;
            font-size: 20px;
            cursor: pointer;
        }

        .contact-info {
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .avatar {
            width: 40px;
            height: 40px;
            background-color: #128c7e;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            font-size: 18px;
            color: white;
        }

        .contact-name {
            font-weight: 600;
            font-size: 16px;
        }

        .header-icons {
            display: flex;
            gap: 16px;
        }

        /* منطقة الرسائل */
        .chat-messages {
            flex: 1;
            padding: 16px;
            overflow-y: auto;
            display: flex;
            flex-direction: column;
            gap: 8px;
            background-image: url('data:image/svg+xml;utf8,<svg width="100" height="100" viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg"><path d="M10 10 L90 10 L90 90 L10 90 Z" fill="none" stroke="%23e0e0e0" stroke-width="1"/><path d="M30 30 L70 30 L70 70 L30 70 Z" fill="none" stroke="%23f0f0f0" stroke-width="1"/></svg>');
            background-size: 300px 300px;
            background-color: #e5ddd5;
        }

        .message {
            display: flex;
            margin-bottom: 2px;
        }

        .message.sent {
            justify-content: flex-end;
        }

        .message-bubble {
            max-width: 80%;
            padding: 8px 12px;
            border-radius: 8px;
            font-size: 15px;
            line-height: 1.4;
            position: relative;
            box-shadow: 0 1px 1px rgba(0,0,0,0.05);
        }

        .message.sent .message-bubble {
            background-color: #d9fdd3;
            border-radius: 8px 0 8px 8px;
            margin-right: 4px;
        }

        .message.received .message-bubble {
            background-color: white;
            border-radius: 0 8px 8px 8px;
            margin-left: 4px;
        }

        .time-stamp {
            font-size: 11px;
            color: #667781;
            text-align: right;
            margin-top: 4px;
            display: flex;
            align-items: center;
            gap: 4px;
        }

        .message.sent .time-stamp {
            justify-content: flex-end;
            color: #667781;
        }

        .message.sent .time-stamp i {
            color: #53bdeb;
            font-size: 12px;
        }

        /* شريط الإدخال */
        .chat-footer {
            background-color: #f0f2f5;
            padding: 12px 16px;
            display: flex;
            align-items: center;
            gap: 8px;
            border-top: 1px solid #d1d7db;
        }

        .input-wrapper {
            flex: 1;
            background-color: white;
            border-radius: 24px;
            padding: 8px 16px;
            display: flex;
            align-items: center;
        }

        .input-wrapper input {
            width: 100%;
            border: none;
            outline: none;
            font-size: 15px;
            background: transparent;
        }

        .action-btn {
            background: none;
            border: none;
            color: #54656f;
            font-size: 22px;
            cursor: pointer;
            padding: 8px;
            border-radius: 50%;
            transition: background 0.2s;
        }

        .action-btn:hover {
            background-color: #e9edef;
        }

        .send-btn {
            color: #075e54;
        }

        /* شريط تمرير مخصص */
        .chat-messages::-webkit-scrollbar {
            width: 6px;
        }

        .chat-messages::-webkit-scrollbar-thumb {
            background-color: #c1c1c1;
            border-radius: 10px;
        }
    </style>
</head>
<body>
    <div class="chat-container">
        <!-- رأس المحادثة -->
        <div class="chat-header">
            <div class="header-left">
                <button class="back-btn"><i class="fas fa-arrow-right"></i></button>
                <div class="contact-info">
                    <div class="avatar">م</div>
                    <span class="contact-name">محمد</span>
                </div>
            </div>
            <div class="header-icons">
                <i class="fas fa-video"></i>
                <i class="fas fa-phone"></i>
                <i class="fas fa-ellipsis-v"></i>
            </div>
        </div>

        <!-- منطقة الرسائل -->
        <div class="chat-messages" id="chatMessages">
            <!-- رسالة مستلمة -->
            <div class="message received">
                <div class="message-bubble">
                    أهلاً بك! كيف يمكنني مساعدتك اليوم؟
                    <div class="time-stamp">11:30 ص</div>
                </div>
            </div>
            <!-- رسالة مرسلة -->
            <div class="message sent">
                <div class="message-bubble">
                    مرحباً! شكراً لتواصلك.
                    <div class="time-stamp">
                        11:31 ص
                        <i class="fas fa-check-double"></i>
                    </div>
                </div>
            </div>
            <!-- رسالة مرسلة أخرى -->
            <div class="message sent">
                <div class="message-bubble">
                    هذا نموذج تفاعلي لواجهة محادثة مشابهة لتطبيق واتساب.
                    <div class="time-stamp">
                        11:32 ص
                        <i class="fas fa-check-double"></i>
                    </div>
                </div>
            </div>
        </div>

        <!-- شريط الإدخال السفلي -->
        <div class="chat-footer">
            <button class="action-btn"><i class="far fa-smile"></i></button>
            <button class="action-btn"><i class="fas fa-paperclip"></i></button>
            <div class="input-wrapper">
                <input type="text" id="messageInput" placeholder="اكتب رسالة..." autocomplete="off">
            </div>
            <button class="action-btn send-btn" id="sendMessageBtn"><i class="fas fa-paper-plane"></i></button>
            <button class="action-btn"><i class="fas fa-microphone"></i></button>
        </div>
    </div>

    <script>
        // وظيفة إرسال رسالة جديدة
        function sendMessage() {
            const input = document.getElementById('messageInput');
            const messageText = input.value.trim();
            
            if (messageText === '') return; // لا تفعل شيئًا إذا كان الحقل فارغًا

            // الحصول على عنصر حاوية الرسائل
            const chatMessages = document.getElementById('chatMessages');
            
            // إنشاء عنصر رسالة جديد
            const newMessage = document.createElement('div');
            newMessage.className = 'message sent';
            
            // الحصول على الوقت الحالي بتنسيق بسيط
            const now = new Date();
            const timeString = now.toLocaleTimeString('ar-EG', { hour: '2-digit', minute: '2-digit' });
            
            // محتوى فقاعة الرسالة
            newMessage.innerHTML = `
                <div class="message-bubble">
                    ${messageText}
                    <div class="time-stamp">
                        ${timeString}
                        <i class="fas fa-check"></i>
                    </div>
                </div>
            `;
            
            // إضافة الرسالة إلى المحادثة
            chatMessages.appendChild(newMessage);
            
            // مسح حقل الإدخال
            input.value = '';
            
            // التمرير التلقائي إلى أسفل المحادثة
            chatMessages.scrollTop = chatMessages.scrollHeight;
        }

        // ربط زر الإرسال بالوظيفة
        document.getElementById('sendMessageBtn').addEventListener('click', sendMessage);
        
        // إرسال الرسالة عند الضغط على مفتاح Enter
        document.getElementById('messageInput').addEventListener('keypress', function(e) {
            if (e.key === 'Enter') {
                e.preventDefault();
                sendMessage();
            }
        });
    </script>
</body>
</html>
