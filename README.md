[index.html](https://github.com/user-attachments/files/36987883/index.html)
<!doctype html>
<html lang="ru"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Wallet Crypto Appsers</title>
<script src="https://telegram.org/js/telegram-web-app.js"></script>
<script src="https://cdn.jsdelivr.net/npm/@tonconnect/ui@2.0.9/dist/tonconnect-ui.min.js"></script>
<style>
body{margin:0;background:#0f1026;color:#f1f1ff;font:16px system-ui,sans-serif;text-align:center}
main{max-width:440px;margin:auto;padding:16px}
#bal{font-size:3rem;margin:24px 0 4px}
.mut{color:#9a9cc4;font-size:.9rem;word-break:break-all}
.acts{display:flex;gap:8px;margin:20px 0}
button{flex:1;font:inherit;border:0;border-radius:14px;padding:14px;background:#7c5cff;color:#fff}
input{box-sizing:border-box;width:100%;margin:4px 0;padding:12px;border-radius:12px;border:1px solid #34366a;background:#191b3d;color:inherit;font:inherit}
.row{background:#191b3d;border-radius:12px;padding:12px;margin:6px 0}
#connect{display:flex;justify-content:center}
</style></head><body><main>
<h2>Wallet Crypto Appsers</h2>
<div id="connect"></div>
<div id="bal">—</div>
<div class="mut" id="addr">Подключите TON-кошелёк</div>
<div class="acts"><button onclick="deposit()">Пополнить</button><button onclick="view('send')">Перевести</button><button onclick="history_()">История</button></div>
<div id="msg" class="mut"></div>
<div id="send" hidden><input id="to" placeholder="Адрес получателя"><input id="sum" inputmode="decimal" placeholder="Сумма в TON"><div class="acts"><button onclick="send()">Отправить</button></div></div>
<div id="list"></div>
</main>
<script>
const $=id=>document.getElementById(id), API='https://toncenter.com/api/v2/';
window.Telegram?.WebApp?.expand();
const ui=new TON_CONNECT_UI.TonConnectUI({manifestUrl:new URL('tonconnect-manifest.json',location.href).href,buttonRootId:'connect'});
const say=t=>$('msg').textContent=t;
const view=id=>{say('');$('list').textContent='';$('send').hidden=id!=='send'};
const get=async q=>{const r=await (await fetch(API+q)).json();if(!r.ok)throw 0;return r.result};
async function balance(){
  if(!ui.account){$('bal').textContent='—';return}
  try{$('bal').textContent=(await get('getAddressBalance?address='+encodeURIComponent(ui.account.address))/1e9).toFixed(3)+' TON'}
  catch(e){say('Не удалось получить баланс, попробуйте позже')}
}
ui.onStatusChange(w=>{
  view();$('addr').textContent=w?TON_CONNECT_UI.toUserFriendlyAddress(w.account.address).replace(/^EQ/,'$&'):'Подключите TON-кошелёк';balance()
});
function deposit(){
  view();if(!ui.account)return say('Сначала подключите кошелёк');
  const a=TON_CONNECT_UI.toUserFriendlyAddress(ui.account.address);
  navigator.clipboard?.writeText(a);say('Отправьте TON на свой адрес: '+a)
}
async function send(){
  const to=$('to').value.trim(),v=$('sum').value.trim().replace(',','.');
  if(!ui.account)return say('Сначала подключите кошелёк');
  if(ui.account.chain!=='-239')return say('Переключите кошелёк на основную сеть');
  if(!/^[EU]Q[A-Za-z0-9_-]{46}$/.test(to))return say('Проверьте адрес получателя');
  if(!/^\d+(\.\d{1,9})?$/.test(v)||!(+v>0))return say('Проверьте сумму');
  const [i,f='']=v.split('.');
  try{
    await ui.sendTransaction({validUntil:Math.floor(Date.now()/1000)+300,network:'-239',messages:[{address:to,amount:(BigInt(i)*1000000000n+BigInt(f.padEnd(9,'0'))).toString()}]});
    say('Перевод отправлен в сеть')
  }catch(e){say('Перевод не подтверждён')}
}
async function history_(){
  view();if(!ui.account)return say('Сначала подключите кошелёк');
  try{
    const txs=await get('getTransactions?limit=10&address='+encodeURIComponent(ui.account.address));
    for(const t of txs){
      const out=t.out_msgs.reduce((s,m)=>s+Number(m.value),0), inc=Number(t.in_msg?.value||0);
      const d=document.createElement('div');d.className='row';
      d.textContent=new Date(t.utime*1000).toLocaleString('ru-RU')+'  '+(out?'−'+out/1e9:'+'+inc/1e9)+' TON';
      $('list').append(d)
    }
    if(!txs.length)say('Операций пока нет')
  }catch(e){say('Не удалось получить историю, попробуйте позже')}
}
</script></body></html>
