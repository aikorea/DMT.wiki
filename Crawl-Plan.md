# 크롤러 구현됨
* [네이버 영어사전 예문](http://endic.naver.com/example.nhn?sLn=kr)
* [네이버 글로벌 회화](http://phrasebook.naver.com/?targetLanguage=en)
* [중앙일보 영어신문학습](http://koreajoongangdaily.joins.com/news/list/list.aspx?gCat=060201)
  - HTML분석 어려운 경우가 있어 일부는 제외되어 구현됨.

# 구현중

# 분석예정 목록
* [고포영어](http://www.go4english.co.kr/xe/)
* [Flitto](https://www.flitto.com/)
* [conyac](https://conyac.cc/ko)
* [TED](http://www.ted.com/) - 웹페이지
  - [한글 자막이 있는 강연](http://www.ted.com/talks?language=ko&page=1)
  - [강연](http://www.ted.com/talks/ken_robinson_says_schools_kill_creativity?language=ko)의 [영어](http://www.ted.com/talks/ken_robinson_says_schools_kill_creativity/transcript?language=en)/[한글](http://www.ted.com/talks/ken_robinson_says_schools_kill_creativity/transcript?language=ko) 자막
  - 문단, 문장별로 구분(문단 구분, 싱크가 맞지 않기도 함)
* [곰플레이어 자막자료실](http://gom.gomtv.com/main/index.html?ch=subtitles&pt=l&menu=subtitles&lang=3&page=1&md5key=) - 자막파일
  - 자막 게시글 페이지에 downJm() -> 다운로드 URL
  - ex)downJm('902968', '900874', 'Hannibal S01E10 Buffet Froid.smi') -> http://gom.gomtv.com/main/index.html/Hannibal%20S01E10%20Buffet%20Froid.smi?ch=subtitles&pt=down&intSeq=902968&capSeq=900874
  - 한글만 있는 자막도 있음/싱크가 안 맞을 수 있다

# Contact needs...
* [WAT 2015 - JPO Patent Corpus](http://lotus.kuee.kyoto-u.ac.jp/WAT/patent/index.html)
* [KAIST Corpus](http://semanticweb.kaist.ac.kr/home/index.php/KAIST_Corpus)