# phan tich loi: o "chuyen re nhat"

## 1. cay chia va cac lan tron cua ma hien tai

du lieu ban dau theo gio:

- ft101: 05:30, gia 250
- ft108: 06:30, gia 290
- ft102: 07:00, gia 310
- ft103: 09:15, gia 250
- ft110: 10:00, gia 275
- ft105: 13:00, gia 290

cay chia:

```text
[ft101, ft108, ft102, ft103, ft110, ft105]
                 /                         \\
    [ft101, ft108, ft102]             [ft103, ft110, ft105]
        /           \\                    /           \\
 [ft101, ft108]   [ft102]          [ft103, ft110]   [ft105]
     /    \\                            /    \\
 [ft101] [ft108]                    [ft103] [ft110]
```

cac lan tron cua ma hien tai:

- lan 1: tron ft101 (250) va ft108 (290). ket qua: [ft101, ft108].
- lan 2: tron [ft101, ft108] voi ft102 (310). ket qua: [ft101, ft108, ft102].
- lan 3: tron ft103 (250) va ft110 (275). ket qua: [ft103, ft110].
- lan 4: tron [ft103, ft110] voi ft105 (290). ket qua: [ft103, ft110, ft105].
- lan 5: tron hai nua [ft101, ft108, ft102] va [ft103, ft110, ft105]. do ma cu dung dau <, khi so sanh 250 voi 250 dieu kien sai nen lay ft103 ben phai truoc ft101 ben trai. ket qua cuoi: [ft103, ft101, ft110, ft108, ft105, ft102].

## 2. lan tron dua ft103 len truoc

ft103 bi dua len truoc ft101 o lan tron cuoi cung, khi tron hai nua da sap xep.

phep so sanh quyet dinh la:

```python
if key(left[i]) < key(right[j]):
```

khi hai gia deu la 250, bieu thuc `250 < 250` la false. chuong trinh chay nhanh else va lay ft103 ben phai truoc ft101 ben trai.

## 3. tinh on dinh va dau so sanh

sap xep on dinh la sap xep ma cac phan tu co cung khoa van giu nguyen thu tu tuong doi nhu trong danh sach dau vao.

tinh on dinh can duoc dam bao ngay trong vong tron, tai buoc chon phan tu tiep theo. khi khoa bang nhau, phai lay phan tu ben trai truoc. sua dieu kien thanh:

```python
if key(left[i]) <= key(right[j]):
```

danh sach dau vao da theo gio tang dan, nen lay ben trai truoc khi bang nhau se giu duoc chuyen som truoc.

## 4. vi sao loi khong lo khi moi chuyen khac gia

neu moi chuyen co gia khac nhau thi khong co hai khoa bang nhau. phep so sanh < se chon dung phan tu co gia nho hon, nen loi mat tinh on dinh khong bieu hien. loi chi lo ra khi co it nhat hai chuyen cung gia.

## 5. lat cat voi k am va cach sua

voi 6 phan tu, `ranked[:-1]` lay 5 phan tu dau va bo phan tu cuoi, nen k = -1 khong tra ve list rong.

voi k = 0, `ranked[:0]` tra ve list rong.

can kiem tra k truoc khi cat list, dat o dau ham `cheapest`:

```python
if k <= 0:
    return []
```

## 6. dung sorted thay the

`sorted(trips, key=lambda t: t[1])` van giu quy dinh cung gia thi chuyen som truoc, vi ham `sorted` cua python la sap xep on dinh. tuy nhien bai nay yeu cau tu cai dat merge sort, nen khong duoc dung `sorted()`.

## 7. do phuc tap va y tuong khi k nho

- thoi gian: merge sort mat o(n log n). tao danh sach ma va cat k phan tu mat toi da o(n). tong the la o(n log n).
- bo nho phu: o(n) cho cac danh sach tam va ket qua trong qua trinh merge sort.
- neu k rat nho va n lon: co the dung heap kich thuoc k de duyet n chuyen va chi giu k chuyen re nhat. do phuc tap co the giam con o(n log k), sau do sap xep k ket qua theo thu tu hien thi.

## 8. bo du lieu thu va ket qua chay thuc te

| du lieu thu | ket qua mong doi | ket qua chay thuc te |
|---|---|---|
| k = 0, du lieu goc | `[]` | `[]` |
| k = 5, danh sach gom a va b | `['a', 'b']` | `['a', 'b']` |
| danh sach rong, k = 3 | `[]` | `[]` |
| ba chuyen cung gia, theo gio la a, b, c; k = 3 | `['a', 'b', 'c']` | `['a', 'b', 'c']` |

## 9. ket qua chay chuong trinh

```text
Ba chuyến rẻ nhất: ['FT101', 'FT103', 'FT110']
Hai chuyến rẻ nhất: ['FT101', 'FT103']
Khách nhập -1: []
Khách nhập 10: 6 chuyến
```
