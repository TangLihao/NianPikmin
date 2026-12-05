
<!DOCTYPE html>
<html lang="zh-TW">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>八邊形座標產生器</title>

<style>
body{
    font-family:Arial,sans-serif;
    max-width:800px;
    margin:20px auto;
    padding:15px;
    background:#f5f5f5;
}

h2{
    text-align:center;
}

input{
    width:100%;
    padding:12px;
    font-size:16px;
    box-sizing:border-box;
    margin-bottom:10px;
}

button{
    padding:12px 18px;
    font-size:16px;
    border:none;
    background:#1976d2;
    color:white;
    cursor:pointer;
    border-radius:6px;
    margin:4px;
}

button:hover{
    background:#1565c0;
}

textarea{
    width:100%;
    height:300px;
    margin-top:15px;
    padding:10px;
    box-sizing:border-box;
    font-family:Consolas,monospace;
    font-size:14px;
}

#status{
    margin-top:10px;
    color:green;
    font-weight:bold;
}
</style>
</head>
<body>

<h2>八邊形座標產生器</h2>

<input
id="center"
placeholder="輸入中心座標，例如：40.5239360, -0.4060820">

<div>
    <button onclick="generateCoords()">產生座標</button>
    <button onclick="copyResult()">📋 複製全部</button>
    <button onclick="clearAll()">清除</button>
</div>

<div id="status"></div>

<textarea
id="result"
readonly
placeholder="產生結果會顯示在這裡"></textarea>

<script>

const RADIUS = 0.00025;

function generateCoords(){

    const input =
        document.getElementById('center').value.trim();

    if(!input){
        showStatus('請輸入中心座標', 'red');
        return;
    }

    const parts = input.split(',');

    if(parts.length !== 2){
        showStatus('格式錯誤', 'red');
        return;
    }

    const lat = parseFloat(parts[0].trim());
    const lon = parseFloat(parts[1].trim());

    if(isNaN(lat) || isNaN(lon)){
        showStatus('座標格式錯誤', 'red');
        return;
    }

    const lonRadius =
        RADIUS / Math.cos(lat * Math.PI / 180);

    const points = [];

    for(let deg=0;deg<360;deg+=45){

        const rad = deg * Math.PI / 180;

        const newLat =
            lat + RADIUS * Math.cos(rad);

        const newLon =
            lon + lonRadius * Math.sin(rad);

        points.push(
            `${newLat.toFixed(6)}, ${newLon.toFixed(6)}`
        );
    }

    points.push(points[0]);

    document.getElementById('result').value =
        points.join('\n');

    showStatus('座標已產生', 'green');
}

async function copyResult(){

    const textarea =
        document.getElementById('result');

    const text = textarea.value;

    if(!text){
        showStatus('沒有可複製的內容', 'red');
        return;
    }

    try{

        if(navigator.clipboard &&
           window.isSecureContext){

            await navigator.clipboard.writeText(text);

            showStatus('✅ 已複製到剪貼簿', 'green');

        }else{

            textarea.removeAttribute('readonly');

            textarea.focus();
            textarea.select();
            textarea.setSelectionRange(
                0,
                textarea.value.length
            );

            document.execCommand('copy');

            textarea.setAttribute('readonly', true);

            showStatus('✅ 已複製到剪貼簿', 'green');
        }

    }catch(err){

        textarea.removeAttribute('readonly');

        textarea.focus();
        textarea.select();
        textarea.setSelectionRange(
            0,
            textarea.value.length
        );

        try{
            document.execCommand('copy');
            showStatus('✅ 已複製到剪貼簿', 'green');
        }catch(e){
            showStatus('❌ 複製失敗，請手動長按複製', 'red');
        }

        textarea.setAttribute('readonly', true);
    }
}

function clearAll(){

    document.getElementById('center').value='';
    document.getElementById('result').value='';

    showStatus('', 'green');
}

function showStatus(msg,color){

    const status =
        document.getElementById('status');

    status.innerText = msg;
    status.style.color = color;
}

</script>

</body>
</html>
