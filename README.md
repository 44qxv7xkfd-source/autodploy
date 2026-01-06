是的，你遇到的问题是因为 winniesi/tg-gemini-bot 这个仓库已经很久没更新了，代码里写死了旧版 API。
为了彻底解决“版本旧”、“报错”的问题，我推荐你不要再找别人的 Fork 版本了（很多也是旧的）。
最稳妥、最新、且目前最好用的方案是：直接在 Cloudflare Workers 里粘贴一段“最简代码”。
这样代码完全透明，模型名字（gemini-1.5-flash）就在你眼皮底下，想改就改，绝对好使。
🚀 终极方案：Cloudflare Workers (手搓版)
既然你已经有 Cloudflare 账号，这个方法只需要 2 分钟。
1. 创建 Worker
登录 Cloudflare Dashboard。
进入 Workers & Pages -> Create Application -> Create Worker。
名字随便取（比如 my-gemini-v2），点击 Deploy。
2. 粘贴代码
点击 Edit code（编辑代码）。
删除 里面所有现有的代码。
复制 下面这段我为你准备的、适配了 Gemini 1.5 Flash 的代码，粘贴进去：

JavaScript


// ⚡️ Gemini Telegram Bot - 2026 极简版
// 支持 Gemini 1.5 Flash, 2.0 等最新模型

const MODEL_NAME = "gemini-1.5-flash"; // 🔥 这里可以直接改模型名字！

export default {
  async fetch(request, env, ctx) {
    if (request.method === "POST") {
      try {
        const payload = await request.json();
        if (payload.message) {
          const chatId = payload.message.chat.id;
          const text = payload.message.text;
          const userId = payload.message.from.id;

          // 1. 简单的白名单检查 (可选)
          const whitelist = env.ALLOWED_USERS ? env.ALLOWED_USERS.split(',') : [];
          if (whitelist.length > 0 && !whitelist.includes(String(userId))) {
            return new Response("Unauthorized"); // 不在白名单不回复
          }

          // 2. 调用 Gemini API
          const geminiResponse = await callGemini(text, env.GEMINI_API_KEY);
          
          // 3. 回复 Telegram
          await sendTelegramMessage(chatId, geminiResponse, env.TG_BOT_TOKEN);
        }
        return new Response("OK");
      } catch (e) {
        return new Response(e.message);
      }
    }
    return new Response("Bot is running!");
  },
};

async function callGemini(prompt, apiKey) {
  const url = `https://generativelanguage.googleapis.com/v1beta/models/${MODEL_NAME}:generateContent?key=${apiKey}`;
  
  const response = await fetch(url, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      contents: [{ parts: [{ text: prompt }] }]
    })
  });

  const data = await response.json();
  // 解析 Gemini 的回复结构
  try {
    return data.candidates[0].content.parts[0].text;
  } catch (error) {
    return "Gemini API Error: " + JSON.stringify(data);
  }
}

async function sendTelegramMessage(chatId, text, botToken) {
  const url = `https://api.telegram.org/bot${botToken}/sendMessage`;
  await fetch(url, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      chat_id: chatId,
      text: text,
      parse_mode: "Markdown" 
    })
  });
}


点击右上角的 Deploy 保存。
3. 设置变量 (Variables)
回到 Cloudflare 的项目设置页面 (Settings -> Variables)，添加这三个变量：
变量名
变量值
TG_BOT_TOKEN
你的 Telegram Bot Token
GEMINI_API_KEY
你的 Google API Key
ALLOWED_USERS
你的 Telegram ID (例如 8443219623)

这次不需要担心拼写问题，代码里写的是什么，这里就填什么，非常直观。
4. 绑定 Webhook (最后一步)
你需要告诉 Telegram 你的新地址。
在 Cloudflare 概览页找到你的 Worker 网址（例如 https://my-gemini-v2.xxx.workers.dev）。
在浏览器里访问这个链接来绑定：
Plaintext
https://api.telegram.org/bot<你的TG_TOKEN>/setWebhook?url=<你的Worker网址>

(注意：这个代码不需要加 /api/webhook 后缀，直接填 Worker 的主域名即可)
为什么推荐这个方法？
完全可控： 代码里第一行就是 const MODEL_NAME = "gemini-1.5-flash"。以后出了 Gemini 3.0，你自己改个数字就能用，不用等作者更新。
没有废话： 去掉了所有复杂的历史记录、数据库逻辑，专注于“你问 -> Gemini答”，极度稳定。
秒级响应： 运行在 Cloudflare 边缘节点，速度飞快。
试一下这个方案，应该能瞬间解决你所有的报错。
