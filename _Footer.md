1.xpath 가 and 뒤에 text 로 이루어졌을경우


위의 경우 해당 상품 제목의 xpath 는 '//android.widget.TextView[@resource-id="[com.ebay.kr](http://com.ebay.kr/).gmarket:id/tvTitle" and @text="생과일 100% 아넬라 과일퓨레 HOP 모음전"]'

위와 같이 xpath 내에 상품명이 포함되어 있고 랜덤한 상품이 노출되는 영역에서 해당 상품의 제목요소를 잡기가 힘들다.

이럴경우 해당 xpath 에서 and 부터 시작하는 조건문 부분을 삭제하고 전체 xpath 에 괄호를 씌운후 뒤에 숫자를 붙여주면 된다.

'(//android.widget.TextView[@resource-id="[com.ebay.kr](http://com.ebay.kr/).gmarket:id/tvTitle"])[2]' 

붙여주는 숫자의 경우 화면내에서 '//android.widget.TextView[@resource-id="[com.ebay.kr](http://com.ebay.kr/).gmarket:id/tvTitle"]' 의 xpath 를 가진 요소의 갯수에 따라 달라지며

원하는 요소를 찾기위해서는 직접 appium inspector 에서 숫자를 붙여가며 검색해보는게 확실하다



2.xpath 가 content-desc 로 이루어졌을경우

'//android.widget.TextView[@content-desc="평점 4.5"]'



이와 같이 @content-desc="평점 4.5" 부분에 평점 4.5 와 같이 특정값이 포함되어있는경우

resource-id 가 있으면 해당 xpath 를 아래와 같이 수정하면 요소를 찾을수 있다.

'(//android.widget.TextView[@resource-id="[com.ebay.kr](http://com.ebay.kr/).gmarket:id/tvReviewPoint"])[2]'

이번경우도 붙이는 숫자는 검색해보는게 확실하다.



3. xpath 로 특정단어가 포함된 요소들 찾는법

//android.widget.Button[@text="연관 상품 50+"]

위와같이 연관상품 50+ 의 경우 뒤의 숫자가 바뀌면 못찾는 경우가 있다

그럴경우 연관 이라는 단어가 포함된 버튼을 찾도록 바꿔주면 된다

@text="연관 상품 50+" 부분을 contains() 함수를 이용하여 contains(@text, '연관')

로 대체해주면 된다.

 //android.widget.Button[contains(@text, '연관')]