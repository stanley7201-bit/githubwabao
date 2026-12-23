# AI 短劇怎麼拍：麵店「很注重衛生」

剛剛那支 29 秒的麵店短劇，寶妹把做法都寫在這裡了。一共八個鏡頭，你把店跟角色換成自己的就可以拍喔。

## 先看劇本

一句話：老闆說很重視衛生，結果收錢、擦汗、抓麵，從頭到尾都是同一雙手套。

| 鏡 | 成片長度 | 畫面 | 台詞 |
|---|---|---|---|
| 1 | 2.7 秒 | 客人端著乾麵，看到老闆戴手套 | 老闆，你們還戴手套喔？ |
| 2 | 4.5 秒 | 老闆舉起手套，很得意 | 當然啦！做吃的，衛生最重要啦！ |
| 3 | 4.6 秒 | 客人放心吃一口 | 難怪吃起來特別安心。 |
| 4 | 1.8 秒 | 廚師從後面喊 | 老闆，收錢喔！ |
| 5 | 3.8 秒 | 老闆用手套收鈔票、找零錢 | 來，找你五十喔！ |
| 6 | 2 秒 | 同一隻手套擦額頭的汗 | （沒有台詞） |
| 7 | 2.5 秒 | 同一隻手套抓麵下鍋 | （沒有台詞） |
| 8 | 7.2 秒 | 客人傻眼，畫面停住、音樂下去，最後摀嘴 | 蛤？！ |

前面七鏡都在鋪，最後一鏡觀眾才會笑出來。所以每一鏡只講一件事，台詞也不要長。

## 做的順序

1. 先寫劇本跟台詞，定了再動手。
2. 每一鏡先做一張參考圖，人、衣服、道具都在圖裡決定好。
3. 用參考圖加提示詞產影片，每一鏡至少拍兩版來挑。
4. 剪接，補環境音跟音效，最後上字幕。

| 客人 | 老闆的手套 | 收錢 | 擦汗 | 抓麵 |
|---|---|---|---|---|
| ![](1_客人.jpg) | ![](2_老闆手套.jpg) | ![](3_找錢.jpg) | ![](4_擦汗.jpg) | ![](5_抓麵.jpg) |

同一個角色不管做幾張圖，衣服、圍裙、手套都要一樣，不然剪起來會像換了一個人。

## 像真人的六條

影片裡先講了前三條，完整的六條在這裡。

1. **眼睛跟著手走。** 收錢看錢，找錢看零錢，講到一半才抬頭看人。一直盯著同一個地方，馬上就變假人。
2. **話跟動作一起。** 「來」配伸手，「五十」配零錢落到對方手上。動作做完才開口會很怪。
3. **開口前先有表情。** 先挑眉或先笑再說話，講完點個頭，或轉頭去忙別的。
4. **語氣要有高低。** 寫清楚哪個字重、哪個字拖長、句尾往上還是往下。
5. **台詞加語助詞。** 啦、喔、欸、蛤，照角色平常講話的樣子加。
6. **拍完關掉聲音再看一次。** 問自己：他在看什麼？為什麼這時候開口？答不出來就重拍。

我們第一版的老闆就是這樣翻車的：六條都沒寫，收錢時眼睛直直看旁邊，只好整段重拍。

## 提示詞範本

把【】換成你的內容。前面的規格每一鏡都一樣，中間照秒數寫動作。

```text
<Image 1> shows 【角色】 in 【場景】: same face, same clothes, same props.
<Audio 1> is the voice-timbre reference for 【角色】 (S1).

[Shot 1] Unedited real phone video at 【場景】, not a commercial.
Vertical 9:16, 24fps, handheld with barely noticeable movement.
Framing, lighting, colour and background exactly as in <Image 1>.
0-1.2s: 【先做什麼，眼睛看哪裡】.
1.2-1.8s: 【抬頭看誰，表情怎麼變】.
1.8-3.6s: 【一邊做什麼動作，一邊說話】.
(S1) 【年紀、身分、口音、語氣高低】: <d>[Chinese] 【台詞】</d>
3.6-5.0s: 【講完做什麼收尾】.
He blinks naturally and his shoulders move as he breathes.
No one else speaks.
```

### 實際用的例子：找錢那一鏡

```text
integrated_multimodal_description: [reference generation + audio reference] [Shot 1] Unedited real phone video recorded by a customer at a small Taiwanese noodle stall at midday, not a commercial. Vertical 9:16, 24fps, handheld with barely noticeable movement. Framing, lighting, colour and background exactly as in <Image 1>. The paying customer stands just outside the right edge of the frame; only the customer's bare hand is visible. The owner is a busy, friendly man in the middle of making change, and his eyes follow what his hands are doing.
0-1.2s: head bowed, he looks down at the coins in his left gloved palm and pushes them together with his right thumb, counting, lips closed, the red banknote tucked in his right hand. The customer's hand turns palm up and waits just below his glove.
1.2-1.8s: he lifts his head toward the customer beyond the right edge, eyebrows going up, a warm grin starting at the corners of his eyes, and his left hand starts moving out toward the customer's hand.
1.8-3.6s: he speaks while he hands the money over, one movement together with the words: on the first word his hand reaches out, then his eyes drop to the customer's palm, and on "五十" the coins slide from his glove into that palm. (S1) an ordinary Taiwanese noodle stall owner in his mid-forties, slightly hoarse, thick local Taiwanese-accented Mandarin, hearty and quick, his pitch swinging widely: the first word long, loud and high like a call, the middle quick and light, "五十" punched, the last particle drawn out and sliding downward with a smile in it: <d>[Chinese] 來，找你五十喔！</d>
3.6-5.1s: he looks back up at the customer, gives one quick nod with his eyes crinkled, his lips close, and he draws his empty left hand back while his eyes go down to the banknote in his right hand. He blinks naturally, his shoulders move as he breathes and his weight shifts as he leans toward the customer and back. The coins stay with the customer; the banknote stays in his right glove. Each hand keeps five natural fingers. No one else speaks. The picture stays clean, with only the scene itself in frame.
```

這一鏡拍了四版才挑到能用的，還剪掉後面多講的一句。拍壞很正常啦，多拍幾版比一直改字有用。

## 用什麼做的

- 影片：MiniMax H3 模型，用 Tela 在自己的電腦上跑（一張 RTX 3090）。
- 速度：三秒的畫面，我們實測從 245 秒變成 74 到 83 秒。這是加速版設定，只比過一組，你的電腦不一定一樣。這支短劇用的是比較慢、比較細的設定，每一鏡大約三到九分鐘。
- 參考圖：Google Flow 的 Nano Banana。

## 工具怎麼準備

先看電腦：要 NVIDIA 的 RTX 30、40 或 50 系列顯卡。我們只在 RTX 3090（24GB）上跑過，作者說比較小的卡也能跑，寶妹沒試過，不敢跟你保證。硬碟至少留 60GB。

1. **裝 Tela。** 到 GitHub 搜尋「tela MiniMax-H3」，在 Releases 下載 Windows 版壓縮檔，解壓到 `C:/tela`，資料夾名稱不要有中文。檔名結尾有 cu134 跟 cu128 兩種：開命令列打 `nvidia-smi`，右上角 CUDA Version 是 13.0 以上選 cu134，12.8 或 12.9 選 cu128，更舊就先更新驅動。
2. **裝 ffmpeg。** 在命令列打 `winget install Gyan.FFmpeg`，裝完把命令列關掉重開。打 `ffmpeg -version` 和 `ffprobe -version` 都有跑出版本，就是裝好了。
3. **下載模型。** 到 Hugging Face 搜尋「Comfy-Org MiniMax-H3」，抓下面四個檔，加起來大約 52GB。在 `C:/tela` 裡自己建一個 `models` 資料夾，照下面的名稱放好：

```text
models/diffusion_models/minimax_h3_ref2va_pruned_int8_convrot.safetensors
models/text_encoders/qwen3vl_32b_minimax_h3_int8_convrot.safetensors
models/vae/minimax_h3_video_vae_int8_convrot.safetensors
models/vae/minimax_h3_audio_vae_fp32.safetensors
```

4. **準備聲音參考。** 每個角色一段三、四秒、只有他在講話的聲音。我們是先不放聲音參考，讓角色隨便講一句，挑到喜歡的聲音就抽出來存成 wav，後面每一鏡都用同一個檔，聲音才不會變來變去。抽聲音用這行：

```text
ffmpeg -i C:/tela/test.mp4 -vn -ar 48000 -ac 2 C:/tela/voice_boss.wav
```

5. **開拍。** 提示詞存成文字檔，圖片對應 `<Image 1>`，聲音對應 `<Audio 1>`。檔案路徑不要有中文，Tela 會讀不到。命令列要先切到 `tela.exe` 所在的資料夾（解壓後找 `bin`），再貼這行：

```text
.\tela.exe render --models C:/tela/models --checkpoint minimax_h3_ref2va_pruned_int8_convrot.safetensors --quant dit=int8 --quant vae-video-dec=int8 --lora none --sampler euler --steps 20 --cfg 1.0 --size 768x1344 --frames 73 --audio generate --ref C:/tela/boss.png --ref C:/tela/voice_boss.wav --seed 1 --prompt @C:/tela/s1.txt -o C:/tela/s1.mp4
```

`--frames 73` 大約是三秒，要五秒就寫 124。`--seed` 換一個數字，就會拍出另一版。

剪接用你平常習慣的剪輯軟體就可以。

## 用之前要知道

- MiniMax H3 的授權有地區限制，產出的影片不能在歐盟、英國、韓國、美國使用或公開展示。要商用請先自己看過授權原文。
- Tela 不是完全開源：個人，還有年營收、募資、營運預算都不到 100 萬美元的小公司可以免費用，商用也可以。其中一項超過就要另外買授權，細節請看授權原文。
- 發布時記得標示 AI 生成。
- 不要拿真人的臉或聲音來做，除非對方同意。

有問題就回來留言，寶妹會看！
