#tPay Ruby SDK install guide
> Rails 환경에서 tPay 결제를 연동하기 위한 가이드 입니다.


## 다운로드
해당 repository를 다운로드 받고 아래의 폴더와 파일을 개발중인 rails project에 복사합니다.
* app/controllers/tpay_controller.rb
* app/views/tpay/*
* lib/tpay_encryptor.rb

## 설정
* 상점ID, 상점 URL, tpay URL 설정 : config/application.rb에 아래 설정을 추가합니다.

`
    config.x.tpay.mid = "tpaytest0m"
    config.x.tpay.local_url = "http://127.0.0.1:3000" #상점 URL로 변경
    config.x.tpay.pay_url = "http://webtx.tpay.co.kr"
`

* 상점 key 설정 : secrets.yml에 아래예저처럼 발급받은 merchant_key를 설정합니다.
    merchant_key: VXFVMIZGqUJx29I/k52vMM8XG4hizkNfiapAkHHFxq0RwFzPit55D3J3sAeFSrLuOnLNVCIsXXkcBfYK1wv8kQ==

## 결제
* 주문에 필요한 정보를 폼으로 받아서 넘겨줍니다.
* 결제 금액과 주문의 위변조 확인을 위해 상점이 관리하는 주문ID (moid)를 넘기고, 결과값을 decryption하여 동일한 값인지 확인이 필요합니다.


`int a =3 `


## 