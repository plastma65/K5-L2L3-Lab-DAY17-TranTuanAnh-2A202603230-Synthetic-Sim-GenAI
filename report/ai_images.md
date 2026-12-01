# Ảnh sinh bằng AI

- Model / công cụ: Stable Diffusion v1.5 (`stable-diffusion-v1-5/stable-diffusion-v1-5`, bản fp16, giấy phép CreativeML OpenRAIL-M) chạy bằng thư viện `diffusers` trên Kaggle (GPU Tesla T4). Scheduler DPM-Solver++ 25 bước, CFG 7.0, ảnh 768×432, seed cố định. Prompt, seed và thông số của từng ảnh nằm trong [`ai_images/provenance.csv`](../ai_images/provenance.csv).
- Prompt (ghi các prompt đã dùng):
  - Phần đuôi chung cho mọi prompt: `, dashcam photo, view from car hood, wide angle, realistic, photographic, sharp focus`
  - Negative prompt: `cartoon, painting, illustration, 3d render, deformed, distorted, disfigured, extra limbs, bad anatomy, blurry, lowres, text, watermark, logo, aerial view, top view`

  | Nhóm | Prompt |
  |---|---|
  | G1 | `Vietnamese residential street, a parked city bus on the right, a small child stepping out from behind the bus into the road` |
  | G2 | `Hanoi street at night, heavy rain, a pedestrian with umbrella crossing the road in front of the car, wet road reflections, street lights` |
  | G3 | `narrow Vietnamese alley in daytime, parked cars along the side, several people walking, tube houses` |
  | G4 (lần 1) | `Vietnamese road in dense fog, a bus and cars ahead, a person standing on the roadside` |
  | G4 (bổ sung, sương) | `foggy morning on a Vietnamese city road, a white bus and two cars driving ahead in the fog, a person walking on the roadside, headlights glowing` |
  | G4 (bổ sung, ngược sáng) | `Vietnamese street at sunrise with strong backlight, sun glare in front, silhouettes of a bus, cars and pedestrians ahead` |
  | G5 | `crowded Vietnamese city street at rush hour, buses, cars, many pedestrians on sidewalk and crossing` |

  So với prompt gợi ý, mình thêm góc nhìn từ nắp capo, negative prompt và chi tiết vật thể (ô, đèn pha). G4 lần 1 chỉ ra đường trống nên phải chạy thêm 8 ảnh với 2 prompt mới, trong đó có biến thể ngược sáng.
- Số ảnh sinh ra: 48 (G1–G3, G5 mỗi nhóm 8; G4 16)            Số ảnh giữ lại: 24 (G1 4 · G2 5 · G3 4 · G4 6 · G5 5)

  Không tính 40 ảnh của lần chạy đầu tiên dùng LCM-LoRA (6 bước): toàn bộ chỉ là mảng màu mờ vì LoRA không được áp vào model, nên bỏ hết và chạy lại với cấu hình trên.

  | Nhóm | Sinh | Giữ | Lý do loại |
  |---|---:|---:|---|
  | G1 | 8 | 4 | 3 ảnh không có xe buýt; 1 ảnh có chữ giả watermark |
  | G2 | 8 | 5 | 1 ảnh bokeh nhòe hết; 1 ảnh nhòe chuyển động, xe bị kéo vệt; 1 ảnh biển hiệu chữ méo |
  | G3 | 8 | 4 | 4 ảnh ngõ trống, không có người hay xe |
  | G4 | 16 | 6 | 6 ảnh lần 1 chỉ có đường trống trong sương; 1 ảnh xe buýt bị cắt gần hết ở mép; 1 ảnh vệt đèn kéo dài không ra hình xe; 2 ảnh xe quá nhỏ |
  | G5 | 8 | 5 | 1 ảnh góc nhìn quá cao, vật nhỏ li ti; 2 ảnh gần như chỉ có xe máy (không thuộc 3 lớp cần gán) |

- Lỗi thường gặp ở ảnh AI:
  - **Bỏ qua ý chính của prompt:** cả 8 ảnh G1 không có trẻ em nào, cũng không có cảnh "bước ra từ sau xe buýt". SD 1.5 vẽ được phố và xe buýt nhưng không dựng được quan hệ không gian "người khuất sau xe". G2 chỉ 2/8 ảnh có người, và đều là người đạp xe chứ không phải người đi bộ qua đường.
  - **Cảnh trống khi điều kiện khó:** với sương mù, model ưu tiên tạo không khí: 6/8 ảnh G4 lần 1 chỉ có đường và cây, không có xe hay người. Ngõ hẹp G3 cũng hay ra ngõ vắng.
  - **Chữ và chi tiết nhỏ hỏng:** biển hiệu là chữ vô nghĩa, giống chữ Hán hoặc Thái hơn tiếng Việt; có ảnh in chữ giống watermark. Biển số, đèn xe, bánh xe ở xa bị nhòe.
  - **Hiệu ứng ảnh quá mức:** đêm mưa thường bị bokeh hoặc nhòe chuyển động mạnh, xe chỉ còn khối đèn, rất khó vẽ box sát.
  - **Bối cảnh lệch Việt Nam:** nhiều ảnh trông giống Thái Lan hoặc Ấn Độ (xe tuk-tuk, xe buýt kiểu cũ, chữ ngoại). Ở đường phố thật Việt Nam xe máy chiếm đa số, nhưng xe máy lại không thuộc 3 lớp cần gán nhãn.
  - **Hình dạng xe phi thực tế:** xe điện hoặc xe buýt dài bất thường (`g5_05`), xe van lai xe buýt (`g4_02`), nên phải cân nhắc khi chọn lớp.
- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - **Hơn:** bối cảnh đa dạng và giống ảnh chụp thật hơn: nhà ống, dây điện, cây, ánh đèn neon, mặt đường ướt phản chiếu rõ. Thời tiết ra đúng ý (đêm mưa, sương, ngược sáng), trong khi lô CARLA S-01 không ảnh nào thấy hạt mưa. Người và xe có ngoại hình khác nhau, còn CARLA dùng một mẫu người đi bộ cho cả 30 ảnh. Mật độ giao thông thật hơn (G5).
  - **Kém:** không có nhãn sẵn nên phải tự gán box; trong khi CARLA cho box, mask, instance và visibility chính xác đến từng pixel. Không điều khiển được bố cục: không đặt được xe buýt ở 10–12 m, không đặt được người ló ra sau xe, không lặp lại được cùng một cảnh với thông số khác. Chi tiết hay sai (chữ, bánh xe, người biến dạng), tỉ lệ loại ảnh cao (24/48 giữ lại). Một số ảnh không đúng bối cảnh Việt Nam. Vì vậy ảnh AI hợp để tăng độ đa dạng về nền và thời tiết, còn ca nguy hiểm cần bố cục chính xác (S-01, G1) vẫn nên sinh bằng mô phỏng.
- Gán nhãn: 130 box (61 `person`, 54 `car`, 15 `bus`) trong [`ai_images/boxes.xml`](../ai_images/boxes.xml). Box được gán trước bằng YOLO11x (COCO; `truck` gộp vào `car`; bỏ `motorcycle`, `bicycle`; bỏ vật dưới khoảng 20×20 px), sau đó rà từng ảnh và sửa tay: bỏ box trùng và box nhận nhầm, đổi lớp xe van sang `car`, thêm người bị sót, chỉnh cờ `occluded` và `truncated`.
