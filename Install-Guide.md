#tPay Ruby SDK install guide
> Rails 환경에서 tPay 결제를 연동하기 위한 가이드 입니다.


## 다운로드
해당 repository를 다운로드 받고 아래의 폴더와 파일을 개발중인 rails project에 복사합니다.
* app/controllers/tpay_controller.rb
* app/views/tpay/*
* lib/tpay_encryptor.rb

## 설정
* 상점ID, 상점 URL, tpay URL 설정 : config/application.rb에 아래 설정을 추가합니다.

```
config.x.tpay.mid = "tpaytest0m"
config.x.tpay.local_url = "http://127.0.0.1:3000" #상점 URL로 변경
config.x.tpay.pay_url = "http://webtx.tpay.co.kr"
```

* 상점 key 설정 : secrets.yml에 아래예저처럼 발급받은 merchant_key를 설정합니다.

```
merchant_key: VXFVMIZGqUJx29I/k52vMM8XG4hizkNfiapAkHHFxq0RwFzPit55D3J3sAeFSrLuOnLNVCIsXXkcBfYK1wv8kQ==
```

## 결제 : checkout
* checkout action을 결제창을 띄우기 위한 action입니다.
* @moid는 상점내에서 사용하는 주문ID 입니다. 결제승인 후 위변조 체크를 위해 사용됩니다.
* @amt는 요청된 결제 금액입니다.
* view/tpay/checkout 의 form에 제품명이나, 고객정보등은 상점에 맞게 수정하여 넘겨서 사용하면 됩니다. 
* 결제요청 파라미터는 아래 테이블을 참조하세요


|파라미터명     |설명       |필수| 비고   |
|------------|----------|---|-------|
|payMethod   |결제수단    |필수|CARD – 신용카드결제<br/>BANK – 계좌이체<br/>VBANK – 가상계좌<br/>CELLPHONE – 핸드폰결제<br/>* 공백(“”) 입력시 통합모드 |
|transType   |에스크로여부 |필수|0: 일반 <br/> 1: 에스크로      |
|goodsName   |상품명	|필수|       |	
|amt	     |금액	|필수|       |
|moid	     |상점주문번호 |   |상점에서 지정한 주문 번호|
|mid	     |상점아이디	|필수|       |
|mallUserId  |구매자아이디 |   |	    |
|buyerName   |구매자명	|   |       |
|buyerTel    |구매자연락처 |   |       |	
|buyerEmail  |구매자이메일 |   |       |	
|parentEmail |보호자이메일 |   |       |
|buyerPostNo |우편번호	|   |       |
|buyerAddr   |배송지주소   |   |  	    |
|mallIp	     |상점 IP	|필수|	    |
|mallReserved|상점예비정보 |   |	    |
|vbankExpDate|입금만료일  |   |가상계좌결제시 필수<br/>(입금만료일은 기본으로 결제일<br/> 기준 7일 이후로 설정 되어있으며<br/> 이 기간을 넘길 수 없습니다.<br/>변경 희망시 문의 해주시면 됩니다.)|
|rcvrMsg	|수취인전달메세지|	|	|
|ediDate	|암호화된 시간|	필수|	|
|encryptData	|암호화된 거래 정보	|필수	|  |
|userIp	       |구매자 IP	|필수|	|
|prdtExpDate	|제공기간	|	|제품의 유효기간 혹은 만료일|
|resultYn	|결제결과페이지표시|		|미입력 시 결과 페이지 미표시|
|quotaFixed	|카드 할부개월 값 고정|	|	할부개월 상점에서 제한할 시 사용|
|domain	        |현재 도메인 정보	|필수	|  |



## 결제 결과 처리 : result
* 결제가 성공하면 tpay로부터 결제 결과를 전송해줍니다.
* 결과 처리에 필요한 정보가 params을 통해 post로 넘어옵니다.
* 그중 결제 요청 시간을 이용하여 decrptor를 생성하여, 암호화된 결제 금액(amt)과 결제 아이디(moid)를 풀어서 원래 값과 같은 값인지 비교를 통해 위변조를 검증할 수 있습니다.
* 값이 동일하면 tpay쪽에 성공결과를 보내주게 됩니다.
* 결제 결과 파라미터는 테이블을 참조하세요

|파라미터명     |설명       |비고   |
|------------|----------|------|
|payMethod   |결제수단	|      |      
|mid	     |상점아이디	|      |
|tid	     |거래번호	|      |
|mallUserId  |구매자아이디	|      |
|amt	     |금액	|복호화해서 상점측 DB에 저장된 값과 비교|
|buyerName   |구매자명     |      |	
|buyerTel    |구매자전화번호 |      |	
|buyerEmail  |구매자이메일	 |      |
|mallReserved|상점예비정보	 |      |
|goodsName   |상품명       |      |	
|moid	     |상점주문번호	 |복호화해서 상점측 DB에 저장된 값과 비교|
|authDate    |승인일자	 |      |
|authCode    |승인번호	 |      |
|fnCd	     |결제카드사코드 |      |	
|fnName	     |결제카드사명	 |      |
|resultCd    |결제결과코드	 |      |
|resultMsg   |결제결과메시지 |      |
|errorCd     |에러코드	 |      |
|errorMsg    |에러메시지	 |      |
|cardQuota   |할부개월수	 |      |
|vbankNum    |가상계좌번호	 |      |
|vbankExpDate|가상계좌만료날짜|	|
|ediDate     |암호화된 시간  |	복호화에 사용|
|cashReceiptType|현금영수증 종류|	|
|receiptTypeNo|현금영수증 번호|	|

## 취소요청 : cancel
* 결제취소를 위해 사용하는 action 입니다.
* 원하는 값으로 파라미터를 셋업하시고, 결제 요청과 동일하게 암호화된 값도 넘겨주면 됩니다.
* 결제 취소를 위한 파라미터는 아래 테이블을 참조하세요

|파라미터명     |설명       |필수| 비고   |
|------------|----------|---|-------|
|mid	     |상점아이디   |필수|	    |
|tid	     |트랜잭션 아이디|필수|	    |
|partialCancelCode|취소구분|필수|0:전체취소,<br/>1:부분취소|
|cancelPw    |취소 패스워드	 |필수|	|
|cancelAmt   |취소 금액	|필수|	|
|cancelMsg   |취소 사유	|   |   |
|encryptData |암호화 데이터	|필수|암호화 방식은 결제요청과 동일|
|ediDate     |암호화된 시간	|필수|	|
|cc_ip       |취소자IP	|필수|	|
|returnUrl   |결제취소결과전송 URL|필수|    |	

## 취소결과처리 : cancel_result
* 취소요청의 결과를 받아볼 수 있습니다.
* 암호화된 값을 decryption 하여 위변조 체크를 할 수 있습니다.
* 취소 결과 처리에 전달되는 파라미터는 아래 테이블을 참조하세요

|파라미터명     |설명       |비고   |
|------------|----------|------|
|payMethod   |지불수단    |      |	
|moid	     |상점 주문번호	|복호화해서 올바른지 비교|
|cancelAmt   |취소금액	|복호화해서 올바른지 비교|
|cancelDate  |취소일자	|   |
|cancelTime  |취소시간	|   |
|cancelNum   |지불수단 별 취소 번호|   |	
|resultCd    |취소 결과 코드|   |	
|resultMsg   |취소 결과 메시지|   |	
|ediDate     |암호화된 시간	|   |
|returnUrl   |결제취소결과전송 URL|   |	

