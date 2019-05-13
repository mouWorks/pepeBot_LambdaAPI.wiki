加上 JS 的測試 [Mocha]
===

```
npm install mocha -g # mocha 執行檔要安裝在 global
npm install mocha --save-dev
npm install should --save-dev
```

```
PS C:\Users\Leo\Code\hello_node> mocha

  #average
    √ should return the average of array
    √ should return NaN when array is empty

  2 passing (29ms)

測試過可以直接用 phpstorm 執行測試的 js
```

### phpstorm

* 加上語法提示
    - setting -> languages and frameworks -> javascript -> libraries
    - 選 `Add` , 增加一個 `Node` 
* 按下 download and install 按鈕

![Img1](https://www.evernote.com/shard/s241/sh/14e0c04d-be46-44f3-9536-6ef42ff93614/2dca755931061efd/res/a798b08d-c0b8-4b6d-a74a-517e86755b88/Image201905121600-2.png)


* 讓 phpstorm 可以執行
    - setting -> languages and frameworks -> node js and npm

![Img2](https://www.evernote.com/shard/s241/sh/14e0c04d-be46-44f3-9536-6ef42ff93614/2dca755931061efd/res/32673e2c-30df-4a2b-9184-020a294c8e80/Image201905121610-3.png)

* 在 phpstorm 測試效果會長這樣

![Img3](https://www.evernote.com/shard/s241/sh/14e0c04d-be46-44f3-9536-6ef42ff93614/2dca755931061efd/res/c181c9be-0c4b-4cae-ba54-5eb65d0189cb/%E8%9E%A2%E5%B9%95%E5%BF%AB%E7%85%A7%202019-05-13%20%E4%B8%8A%E5%8D%8810.07.08.png)



