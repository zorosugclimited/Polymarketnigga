import axios from "axios";  
  
const WHALE_AMOUNT = 5000;  
const TELEGRAM_TOKEN = "8398872749:AAGN_h1IcbxrqJ5Mj09wfs-Mhi4gOOQpeH8";  
const CHAT_ID = "5914910209";  
  
let lastTradeId = 0;  
  
async function checkTrades() {  
  const res = await axios.get("https://api.polymarket.com/v1/trades?limit=50&sort=desc");  
  const trades = res.data;  
  
  const newWhales = trades.filter(t => t.size >= WHALE_AMOUNT && t.id > lastTradeId);  
  
  for (const t of newWhales) {  
    const msg = `🐋 Whale Alert!\n$${t.size} on ${t.market}`;  
    await axios.post(`https://api.telegram.org/bot${TELEGRAM_TOKEN}/sendMessage`, {  
      chat_id: CHAT_ID,  
      text: msg  
    });  
  }  
  
  if (newWhales.length > 0) lastTradeId = newWhales[0].id;  
}  
  
setInterval(checkTrades, 60 * 1000);  
