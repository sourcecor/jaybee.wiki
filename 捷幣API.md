1.uLkJSon.pas copy到專案的資料夾 (處理回傳Json文件的工具)
2.libeay32.dll ,ssleay32.dll copy到專案資料夾 (處理ssl的libray 和 indy 9.0搭)

## API說明 
### 1. 查詢捷幣餘額
   輸入參數:捷幣卡號，回傳參數 1(param1):是否存在此卡號 : exist 存在  ,not exist 不存在
   回傳參數2(param2): 捷幣餘額 
   測試時期網址https://www.wuduhouse.com/
   之後會改到  https://www.jaybee-bear.com/

### 2. 輸入交易明細 
   輸入基本參數:捷幣卡號 
*    參數1: 客戶代號 custom_no 
*    參數2: 交易日期 data_date 格式 2016-07-14 (文字) 
*    參數3: 交易單號 sale_no   
*    參數4: 交易類別 data_type_no (SA:銷售 SE:銷退)  
*    參數5: 交易金額 opt_amt (實際付款金額 扣除捷幣抵扣後的金額)  20點捷幣抵扣1元
*    參數6: 本次捷幣抵扣點數  redeem_amt 
*    參數7: 本次交易捷幣獲得點數 reward_amt  交易金額每5元換1點捷幣點數 

*    回傳參數 param2 : save ok
   
## 結帳流程:
1.   店員詢問是否有捷幣卡號
1.   結帳畫面有「捷幣折抵」按紐
1.   帶出輸入捷幣卡號畫面 showmodel (只能在這個screen)
1.   店員輸入捷幣卡號，按查詢。
1.   若有查到 (param1 exist)，上面輸入捷幣卡號的欄位readonly = true。
     下面帶出捷幣餘額(readonly = true)，
     及本次兌換點數的輸入欄位(預設=捷幣點數，控制它不得小於0，不得大於捷幣餘額
1.   若沒查到，shoemessage(無此捷幣卡號)
1.   店員按確定，若有查到，帶出捷幣卡號、兌換點數、折價金額。
1.     折價金額 =兌換點數 /20 ，四捨五入取整數。 (店員也可按取消)     
1.   結帳畫面下，店員按下確定。在資料save前透過API寫入捷幣存摺資料庫。 (data_type_no ='SA')

     捷幣卡號和兌換點數要寫在發票上，客戶退貨時要沖回

## 退貨結帳流程：
  和銷售一樣，不同的地方在
  5.因為要退回它原本兌換的點數，所以控制不得小於0，不得大於2000(防呆積制)。避免店員
    KEY錯
  8.data_type_no ='SE'