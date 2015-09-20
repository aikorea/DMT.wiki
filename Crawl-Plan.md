# 크롤러 구현됨
* [네이버 영어사전 예문](http://endic.naver.com/example.nhn?sLn=kr)
* [네이버 글로벌 회화](http://phrasebook.naver.com/?targetLanguage=en)
* [중앙일보 영어신문학습](http://koreajoongangdaily.joins.com/news/list/list.aspx?gCat=060201)
  - HTML분석 어려운 경우가 있어 일부는 제외되어 구현됨.
* [TED](http://www.ted.com/)
  - 싱크가 맞는 1477개 강연, 411536 문장 크롤

# 구현중롤

# 분석예정 목록
* [고포영어](http://www.go4english.co.kr/xe/)
* [Flitto](https://www.flitto.com/)
* [conyac](https://conyac.cc/ko)
* [곰플레이어 자막자료실](http://gom.gomtv.com/main/index.html?ch=subtitles&pt=l&menu=subtitles&lang=3&page=1&md5key=) - 자막파일
  - 자막 게시글 페이지에 downJm() -> 다운로드 URL
  - ex)downJm('902968', '900874', 'Hannibal S01E10 Buffet Froid.smi') -> http://gom.gomtv.com/main/index.html/Hannibal%20S01E10%20Buffet%20Froid.smi?ch=subtitles&pt=down&intSeq=902968&capSeq=900874
  - 한글만 있는 자막도 있음/싱크가 안 맞을 수 있다

# Contact needs...
* [WAT 2015 - JPO Patent Corpus](http://lotus.kuee.kyoto-u.ac.jp/WAT/patent/index.html)
* [KAIST Corpus](http://semanticweb.kaist.ac.kr/home/index.php/KAIST_Corpus)