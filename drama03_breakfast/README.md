# AI 短劇怎麼拍：早餐店「現做的最安心」

這支重拍了十幾版，最後都卡在眼睛。寶妹把改過的寫法整理在這裡，你把店跟角色換成自己的就可以拍喔。

## 先看分鏡表

一句話：老闆說用夾子最衛生，結果客人想到，他的手剛剛才摸過錢。

| 鏡 | 成片長度 | 畫面 | 眼睛看哪裡 | 台詞 |
|---|---|---|---|---|
| 1 | 2.8 秒 | 老闆把零錢放到客人手上 | 客人 → 零錢 → 客人 | 收你一百，找四十五喔 |
| 2 | 2.3 秒 | 放生菜 | 生菜 | 啊，菜給你多放一點嘿 |
| 3 | 2.9 秒 | 拿夾子夾火腿 | 火腿跟夾子，講完看客人 | 你看我們都用夾子，比較衛生啦！ |
| 4 | 3.3 秒 | 壓吐司，中間切到小姐在看 | 三明治 | 來，壓一下齁，比較不會散啦 |
| 5 | 2 秒 | 裝進紙袋、折袋口 | 袋口 | （沒有台詞） |
| 6 | 3.6 秒 | 小姐覺得怪怪的 | 老闆的手 → 老闆的臉 | 欸老闆……你手剛剛不是才摸過錢嗎？ |
| 7 | 3.7 秒 | 老闆笑著把紙袋推過來 | 小姐 | 哎唷，不用擔心啦，不乾不淨吃了才不會生病啦！ |
| 8 | 4.6 秒 | 小姐瞬間傻眼，畫面停住、音樂下去 | 老闆 | （沒有台詞） |
| 9 | 2.7 秒 | 小姐用指尖拎起紙袋，一臉嫌棄 | 紙袋 → 老闆 | （沒有台詞） |

分鏡表多加「眼睛看哪裡」這一欄就好。填不出來的那一鏡，拍出來八成也是放空的。

## 眼神提示詞範本

把【】換成你的內容：

```text
0-0.9s: he looks straight at 【誰】, both eyes focused together on 【對方的臉】, 【表情】; meanwhile 【手在做什麼】.
0.9-1.5s: his eyes drop to 【手上的東西】 for a moment, 【在確認什麼】.
1.5-2.6s: his eyes come back up to 【對方的臉】 and stay there as he finishes the sentence with 【講完的表情】.
2.6-3.3s: lips closed, he turns his eyes down to 【下一件要做的事】.
His eyes are lively and always rest on something: 【東西一】 or 【東西二】.
```

### 實際用的例子：找錢那一鏡

```text
0-0.9s: already talking, he looks straight at the customer standing right behind the phone, both eyes focused together on her face, eyebrows up, a friendly nod; meanwhile his fingertips let go of the fifth coin, which settles flat beside the four coins in her palm.
0.9-1.5s: his eyes drop to the coins in her palm for a moment, checking the change, his empty right hand drawing back over the bread toward himself.
1.5-2.6s: his eyes come back up to her face and stay there as he finishes the sentence with a small nod and a warm half smile, crow's feet at his eyes.
2.6-3.3s: lips closed, he turns his eyes down to the bread and his right hand reaches for it.
His eyes are lively and always rest on something: her face or the coins.
```

### 低頭做事的時候

低頭的鏡頭最容易壞：頭明明低著，眼睛卻看前面。加這一段：

```text
Whenever he works, his head is bowed as in the first frame, his nose points at 【手上的東西】 and his lowered eyes rest exactly on it, following it with tiny movements as his fingers move, the way a man watches what his own hands are doing.
```

## 四個我們踩過的坑

1. **第一張圖就要看對地方。** 圖裡的老闆眼睛看前面，提示詞怎麼寫都救不太回來。我們是把圖改成低頭、鼻子對著三明治，再重拍才好的。
2. **不要只看縮圖。** 眼神放空要把臉放大才看得出來，我們自己就漏看過一次。
3. **一鏡多拍幾版。** 後來重拍的鏡頭，每一鏡都拍三版以上再挑。
4. **嚇到的反應要快。** 小姐傻眼那一下，AI 本來花了一秒半慢慢張大眼睛，看起來很假。我們把中間的格子抽掉，只留 4 格，不到半秒就瞪大眼，馬上順很多。

拍完關掉聲音看一次，每一鏡都問：他在看什麼？答不出來就重拍。

## 工具跟安裝

用的工具跟前面的麵店短劇一樣（MiniMax H3 模型，用 Tela 在自己的電腦上跑），需要 NVIDIA 顯示卡。安裝步驟、模型檔名跟拍攝指令都寫在[麵店那份教學](../drama01_noodle/README.md)，照著做就可以。

## 用之前要知道

- MiniMax H3 的授權有地區限制，產出的影片不能在歐盟、英國、韓國、美國使用或公開展示。所以這份教學沒有放影片截圖。要商用請先自己看過授權原文。
- 發布時記得標示 AI 生成。
- 不要拿真人的臉或聲音來做，除非對方同意。

有問題就回來留言，寶妹會看！
