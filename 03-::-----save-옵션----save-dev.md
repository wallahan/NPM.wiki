### --save 옵션 , --save-dev 옵션 차이
<pre>
<code>
npm install npm --save
npm install npm --save-dev 
</code>
</pre>

***
***

## 아무것도 쓰지않은것, --save는 동일하게 동작한다.
<pre>
<code>
npm install express 
npm install epxress --save
</code>
</pre>
- 위는 똑같이 package.json > dependencies객체안에 기록

***
***

## --save-dev은 devDependencies 객체안에 기록
<pre>
<code>
npm install epxress --save-dev
</code>
</pre>
<img src = "https://github.com/wallahan/NPM/blob/master/images/dev.png"></img>
