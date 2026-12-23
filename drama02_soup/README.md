# AI 演員的表情怎麼寫：麵店「湯頭祖傳秘方」

剛剛那支短劇，最後客人喊「鹹香？！」的那張臉，第一版其實超淡定。寶妹把後來怎麼改的寫在這裡，你可以直接拿去套。

## 先看劇本

一句話：客人誇湯好喝，老闆說是祖傳秘方，結果鹹香的來源是廚師的汗。

| 鏡 | 成片長度 | 畫面 | 台詞 |
|---|---|---|---|
| 1 | 3.4 秒 | 客人喝一口湯 | 哇…… |
| 2 | 4.9 秒 | 客人抬頭問老闆 | 這湯也太香了吧！老闆，你們湯是怎麼熬的啊？ |
| 3 | 3.5 秒 | 老闆邊攪湯邊講，很得意 | 祖傳秘方啦！熬一整晚欸，料都在裡面啦！ |
| 4 | 2 秒 | 客人點點頭 | 難怪那麼鹹香…… |
| 5 | 1.8 秒 | 廚師滿頭大汗，往外面喊 | 老闆，湯快燒乾了！ |
| 6 | 1.5 秒 | 老闆頭也不回 | 再熬一下就好！ |
| 7 | 2.5 秒 | 汗從廚師鼻尖滴進湯裡 | （沒有台詞） |
| 8 | 7.7 秒 | 客人懂了，畫面停住、音樂下去，最後摀嘴 | ……鹹香？！ |

第 4 鏡跟第 8 鏡講的是同一個詞。前面講得越滿足，後面那張臉就要越驚嚇，所以表情沒演出來，整支就不好笑了。

## 不要寫心情，寫臉在做什麼

「她很驚訝」這種寫法太籠統，沒講眼睛、嘴巴要做什麼。把它拆成看得到的動作就好多了：

![](1_改寫前後.jpg)

| 部位 | 這一鏡怎麼寫 |
|---|---|
| 眼睛 | 瞪圓，黑眼珠四周都看得到眼白 |
| 眉毛 | 抬到最高 |
| 下巴 | 往脖子縮 |
| 嘴巴 | 倒抽一口氣，講完還合不起來 |

再來是三個小地方：

1. **寫出第幾秒。** 先愣半秒，再瞪眼，再講話，再摀嘴。照順序來，觀眾才跟得上她在想什麼。
2. **不要寫 frozen、flat 這種字。** 我們本來想要她「愣住」，結果整個人變得很冷靜。
3. **最後補一句不要什麼。** 例如 never calm and never amused，不然她有時候會笑出來。

## 直接複製的四種表情

這四段都是短劇裡真的用過的，把主詞換成你的角色就好。

驚嚇（第 8 鏡）：

```text
0-0.5s: she stares off camera-left, lips together.
0.5-1.3s: her eyes snap wide open, round, with the white visible all around the irises, her eyebrows jump as high as they can go, her chin pulls back into her neck and she gasps.
1.3-2.4s: she blurts it out only once, louder than before, in disbelief, the last syllable shooting upward: <d>[Chinese] ……鹹香？！</d>
2.4-3.4s: her jaw drops and stays open in a wide round O, her eyes still bulging, one corner of her upper lip lifting in horror.
She is horrified throughout, never calm and never amused.
```

想吐（第 8 鏡後半）：

```text
3.4-5.1s: her eyes drop to the soup bowl, her face crumples, she claps one hand over her mouth with eyes squeezed shut and turns away from the bowl, shoulders jerking twice as she gags, the hand staying over her mouth until the end.
```

小驚喜（第 1 鏡）：

```text
1.6-2.1s: she lowers the bowl clear of her mouth, to chest height, and swallows.
2.1-3.0s: her eyes open a little wider, pleasantly surprised, and she says quietly: <d>[Chinese] 哇……</d>
3.0-3.7s: her lips close and she looks down at the soup in the bowl.
```

得意（第 3 鏡）：

```text
0.3-3.4s: he speaks while stirring, casual and proud: <d>[Chinese] 祖傳秘方啦！熬一整晚欸，料都在裡面啦！</d>
At 1.2s he glances down at the pot, blinks, and looks back up; on the last phrase his eyebrows lift briefly and settle again.
At 3.4s the line ends and his lips close into a small proud smile.
```

## 自己寫一張臉

先對著鏡子演一次，看自己哪裡動了，照順序填：

```text
0-0.5s: 【還沒反應過來，眼睛看哪裡】.
0.5-1.3s: 【眼睛怎麼變】, 【眉毛怎麼變】, 【頭或下巴往哪裡動】, 【呼吸怎麼變】.
1.3-2.4s: 【怎麼講這句話，大聲還小聲，句尾往上還是往下】: <d>[Chinese] 【台詞】</d>
2.4-3.4s: 【講完臉停在什麼樣子】.
【整段都是什麼情緒，不可以出現什麼情緒】.
```

拍出來還是不對的話，看一下你的參考圖。我們在另一集遇過，參考圖是微笑的，她嚇到的時候嘴角還是會往上翹。換一張已經嚇到的圖當參考就好了。

這一鏡我們改完提示詞拍了四版才挑到一版。不要改一個字就放棄，多拍幾版比較快。

## 工具跟安裝

用的工具跟上一支麵店短劇一樣（MiniMax H3 模型，用 Tela 在自己的電腦上跑），需要 NVIDIA 顯示卡。安裝步驟、模型檔名跟拍攝指令都寫在[上一份教學](../drama01_noodle/README.md)，照著做就可以。

## 用之前要知道

- MiniMax H3 的授權有地區限制，產出的影片不能在歐盟、英國、韓國、美國使用或公開展示。所以這份教學沒有放影片截圖。要商用請先自己看過授權原文。
- 發布時記得標示 AI 生成。
- 不要拿真人的臉或聲音來做，除非對方同意。

有問題就回來留言，寶妹會看！
