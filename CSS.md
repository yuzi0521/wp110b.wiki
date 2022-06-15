# 基礎語法  
### 元素 {屬性:屬性值}
  + 範例:
     ```CSS
      p {
          color: red;
          text-align: center;
      } 
      ```
|項目|方法|備註|
|---|---|---|
|內部CSS|在```<style></style>```內定義樣式|
|內聯 CSS|標籤內使用style|範例：```<h1 style="color:blue;text-align:center;">This is a heading</h1>```|
|外部CSS|在需要使用外部CSS的html導入鏈接|範例：```<link rel="stylesheet" type="text/css" href="mystyle.css">```|
|註釋|```/* */```|