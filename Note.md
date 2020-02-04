## ปรับปรุงเสียง
ให้ทำการ resample them to be 16000 ด้วยคำสั่ง `for i in *.wav; do ffmpeg -i "$i" -ar 16000 "/home/wannaphong/tts/sound/wavs-new/$i"; done` จะได้เสียงที่ดีขึ้น