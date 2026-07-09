# monster-gachisei-shindan
モンストやり込み度を客観的に診断！
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0">

<title>ストライカー格付け ～モンストガチ勢度診断～</title>

<link rel="stylesheet" href="style.css">
</head>

<body>

<!-- ローディング -->

<div id="loading-screen">

<div class="loading-logo">
ストライカー格付け
</div>

<div class="loading-text">
王宮へ案内しています...
</div>

</div>

<!-- タイトル画面 -->

<section id="title-screen">

<div class="castle-overlay"></div>

<div class="title-box">

<h1>

ストライカー格付け

</h1>

<h2>

～モンストガチ勢度診断～

</h2>

<p>

20の質問からあなたのストライカーとしての実力を判定します。

</p>

<input

type="text"

id="nickname"

maxlength="15"

placeholder="ニックネーム（任意）">

<button id="start-button">

診断開始

</button>

</div>

<div class="fan-text">

※非公式ファンメイド診断サイトです。

</div>

</section>

<!-- 質問画面 -->

<section id="quiz-screen" class="hidden">

<div class="question-header">

<div id="question-count">

Question 1 / 20

</div>

<div class="progress">

<div id="progress-bar"></div>

</div>

</div>

<div class="question-box">

<h3 id="question-title">

ここに質問が表示されます

</h3>

</div>

<div class="answer-buttons">

<button class="answer yes">

はい

</button>

<button class="answer maybe">

ときどき

</button>

<button class="answer no">

いいえ

</button>

</div>

</section>

<!-- 判定画面 -->

<section id="judge-screen" class="hidden">

<h2>

判定中...

</h2>

<div class="judge-bar">

<div id="judge-progress"></div>

</div>

<p>

あなたのストライカー情報を解析しています...

</p>

</section>

<!-- ドラムロール -->

<section id="drum-screen" class="hidden">

<h2>

結果発表

</h2>

<div class="drum-animation">

🥁🥁🥁🥁🥁

</div>

</section>

<!-- 結果 -->

<section id="result-screen" class="hidden">

<h2>

診断結果

</h2>

<img

id="rank-image"

src=""

alt="ランク画像">

<h1 id="rank-name">

ガチ勢

</h1>

<div id="rank-title">

称号

</div>

<div id="rank-comment">

コメント

</div>

<button id="share-button">

Xでシェア

</button>

<button id="retry-button">

もう一度診断

</button>

</section>

<script src="script.js"></script>

</body>
</html>