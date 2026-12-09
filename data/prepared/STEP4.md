# Bước 4 · Nhãn YOLO

- Nhãn hiện (base/dev/test/holdout): `data/bdd100k/images_hf/labels/100k`
- Nhãn pool (ẩn): `data/prepared/pool_labels_hidden`
- Danh sách ảnh: `data/prepared/lists`

| Tập | Ảnh | Vật | pedestrian | rider | car | truck | bus | train | motorcycle | bicycle | traffic light | traffic sign |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| base | 3000 | 55017 | 3886 | 209 | 29952 | 1310 | 457 | 7 | 132 | 321 | 8272 | 10471 |
| dev | 1000 | 18309 | 1208 | 60 | 10393 | 417 | 194 | 0 | 50 | 76 | 2514 | 3397 |
| test | 5000 | 92901 | 6526 | 320 | 51123 | 2142 | 791 | 12 | 228 | 520 | 13587 | 17652 |
| holdout | 5000 | 92616 | 6735 | 329 | 51381 | 2102 | 806 | 3 | 224 | 487 | 13296 | 17253 |
| pool | 20000 | 368259 | 25857 | 1277 | 204593 | 8532 | 3295 | 29 | 918 | 2065 | 53056 | 68637 |
