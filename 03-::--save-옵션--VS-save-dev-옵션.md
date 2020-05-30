### --save 옵션 , --save-dev 옵션 차이는 무엇일까?
<pre>
<code>
npm install npm --save
npm install npm --save-dev 
</code>
</pre>

***
<br>

### 1) 아무것도 쓰지않은것, --save는 동일하게 동작한다.
<pre>
<code>
npm install express 
npm install epxress --save
</code>
</pre>
=> 결과 : 똑같이 package.json > dependencies객체안에 기록

<br>
<br>

### 2) --save-dev은 devDependencies 객체안에 기록
<pre>
<code>
npm install epxress --save-dev
</code>
</pre>
<img src = "https://github.com/wallahan/NPM/blob/master/images/dev.png"></img>

<br>
<br>

### 3) package-lock.json 에는 --save, --save-dev 동일하게 기록

<br>
<br>

### 4) 활용에 무슨 차이가 있는가?
- package.json 파일 dependencies 객체, devDependencies객체 <br> 둘중에 어디에 저장되느냐가 무슨 의미인가?

<pre>
<code>
npm install
</code>
</pre>
=> 결과 : dependencies, devDependencies객체 안 모든 모듈을 설치한다. <br>
<br>
<pre>
<code>
npm install --production
</code>
</pre>
=> 결과 : devDependencies객체 안 모든 모듈은 설치하지않는다. <br>
          ( dependencies 객체안 모듈만 설치한다 )
***
END
