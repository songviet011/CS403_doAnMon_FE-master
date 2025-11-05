<template>
  <div>
    <!-- Nút mở chat -->
    <div class="chat-toggle" @click="toggleChat">
      <span v-if="!isOpen">💬 Chat</span>
      <span v-else>✖</span>
    </div>

    <!-- Hộp chat -->
    <div v-if="isOpen" class="chat-container">
      <h2>Chat với AI</h2>
      <div class="chat-box">
        <div v-for="(msg, index) in messages" :key="index" class="message">
          <strong>{{ msg.sender }}:</strong> {{ msg.text }}
        </div>
        <!-- Hiển thị đang gõ -->
        <div v-if="isTyping" class="message typing">
          <strong>AI:</strong> <span class="dot"></span><span class="dot"></span
          ><span class="dot"></span>
        </div>
      </div>

      <div class="quick-options">
        <button
          v-for="(option, index) in quickReplies"
          :key="index"
          @click="sendQuickReply(option)"
        >
          {{ option.text }}
        </button>
      </div>

      <div class="input-container">
        <input
          v-model="userInput"
          @keyup.enter="sendMessage"
          placeholder="Nhập tin nhắn..."
        />
        <button @click="sendMessage">Gửi</button>
      </div>
    </div>
  </div>
</template>

<script>
import axios from "axios";

export default {
  data() {
    return {
      userInput: "",
      messages: [
        { sender: "AI", text: "Xin chào! Tôi có thể giúp gì cho bạn?" },
      ],
      isOpen: false,
      isTyping: false,
      quickReplies: [
        {
          text: "Liên hệ hỗ trợ",
          reply: "Bạn có thể liên hệ hỗ trợ qua email: support@example.com",
        },
        {
          text: "Khuyến mãi",
          reply:
            "Chúng tôi đang có chương trình giảm giá 20% cho đơn hàng đầu tiên!",
        },
      ],
    };
  },
  methods: {
    toggleChat() {
      this.isOpen = !this.isOpen;
    },
    async sendMessage() {
      if (!this.userInput.trim()) return;

      // Thêm tin nhắn của người dùng
      this.messages.push({ sender: "Bạn", text: this.userInput });

      const messageToSend = this.userInput;
      this.userInput = ""; // Xóa input ngay lập tức

      // Hiển thị đang gõ
      this.isTyping = true;

      try {
        const response = await axios.post(
          "http://127.0.0.1:8000/api/customer/chat",
          {
            message: messageToSend,
          }
        );

        // Ẩn đang gõ
        this.isTyping = false;

        // Thêm tin nhắn AI
        this.messages.push({ sender: "AI", text: response.data.reply });
      } catch (error) {
        this.isTyping = false;
        console.error("Lỗi:", error);
        this.messages.push({
          sender: "AI",
          text: "Xin lỗi, đã xảy ra lỗi khi gửi tin nhắn.",
        });
      }

      this.$nextTick(() => {
        // Cuộn xuống cuối chat
        const chatBox = this.$el.querySelector(".chat-box");
        chatBox.scrollTop = chatBox.scrollHeight;
      });
    },
    sendQuickReply(option) {
      this.messages.push({ sender: "Bạn", text: option.text });
      this.messages.push({ sender: "AI", text: option.reply });
    },
  },
};
</script>

<style>
.chat-toggle {
  position: fixed;
  bottom: 20px;
  right: 25px;
  background: #007bff;
  color: white;
  padding: 12px 20px;
  border-radius: 50px;
  cursor: pointer;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.15);
  font-size: 16px;
  z-index: 9999; /* đảm bảo luôn hiển thị trên cùng */
  transition: all 0.3s ease;
}
.chat-toggle:hover {
  background: #0056b3;
}

/* Khung chat */
.chat-container {
  position: fixed;
  bottom: 80px;
  right: 25px;
  width: 360px;
  background: #fff;
  border: 1px solid #ccc;
  border-radius: 10px;
  box-shadow: 0 6px 20px rgba(0, 0, 0, 0.25);
  padding: 15px;
  z-index: 9998; /* dưới nút toggle */
  animation: slideUp 0.3s ease-out;
}

/* Hiệu ứng bật */
@keyframes slideUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.chat-box {
  height: 300px;
  overflow-y: auto;
  border: 1px solid #eee;
  padding: 10px;
  margin-bottom: 10px;
  border-radius: 5px;
  background: #fafafa;
}

.message {
  margin: 6px 0;
  padding: 6px 10px;
  border-radius: 5px;
  background: #f1f1f1;
}

.message strong {
  color: #007bff;
}

.typing .dot {
  display: inline-block;
  width: 6px;
  height: 6px;
  margin: 0 2px;
  background: #007bff;
  border-radius: 50%;
  animation: blink 1.4s infinite both;
}
.typing .dot:nth-child(2) {
  animation-delay: 0.2s;
}
.typing .dot:nth-child(3) {
  animation-delay: 0.4s;
}

@keyframes blink {
  0%,
  80%,
  100% {
    opacity: 0;
  }
  40% {
    opacity: 1;
  }
}

.quick-options {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 8px;
  margin-bottom: 10px;
}
.quick-options button {
  background: #007bff;
  color: white;
  border: none;
  padding: 8px;
  border-radius: 5px;
  font-size: 13px;
  cursor: pointer;
}
.quick-options button:hover {
  background: #0056b3;
}

.input-container {
  display: flex;
  width: 100%;
}
.input-container input {
  flex: 1;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 5px 0 0 5px;
  font-size: 14px;
}
.input-container button {
  padding: 10px;
  background: #007bff;
  color: white;
  border: none;
  border-radius: 0 5px 5px 0;
  cursor: pointer;
  font-size: 14px;
  width: 80px;
}
</style>
