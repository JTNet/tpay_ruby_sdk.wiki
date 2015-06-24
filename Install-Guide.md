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

## 결제 : Checkout
* checkout action을 결제창을 띄우기 위한 action입니다.
* @moid는 상점내에서 사용하는 주문ID 입니다. 결제승인 후 위변조 체크를 위해 사용됩니다.
* @amt는 요청된 결제 금액입니다.
* view/tpay/checkout 의 form에 제품명이나, 고객정보등은 상점에 맞게 수정하여 넘겨서 사용하면 됩니다. 

## 결제 : Result
* 결제가 성공하면  