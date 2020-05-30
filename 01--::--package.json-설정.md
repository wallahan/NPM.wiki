***
### package.json 설정 필요성

- pakage.json을 참조해, nodejs에 필요한 모듈을 설치하게되는데 <br>
기본으로 하게되면 의도치않은 모듈들이 설치 될수있다. 

* 프로젝트에 npm init를 하지않고, --save 옵션을 하면<br> 
  불필요한 모듈이 없는 pakage.json 파일이 생성되지않는다.

***
***
### package.json 기본 생성 방법

1) 프로젝트 폴더에서 npm init 
<pre>
<code>
npm init
</code>
</pre>

- 기본으로 입력해야하는 정보를 바꿀수있는데,
enter를 치면 ()안에 자동으로 생성된 기본정보가 들어가게된다 

<img src = "https://github.com/wallahan/NPM/blob/master/images/setting.png"></img> <br>

enter를 일단 치고 나중에 pakage.json파일에서 변경할수있으니
enter를 치면 된다 

***
***
### --save 옵션 
- 프로젝트 폴더내 모듈을 설치하는 방식
<pre>
<code>
npm install npm --save
</code>
</pre>

<br>
- install 모듈정보 : package.json > dependencies객체안 <br>
<img src = "https://github.com/wallahan/NPM/blob/master/images/dependencies.png"></img>

***
END