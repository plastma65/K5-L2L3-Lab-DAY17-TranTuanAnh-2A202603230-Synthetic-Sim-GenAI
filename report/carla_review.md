# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Ngã ba giữa khu phố, có toà nhà đỏ bên trái. Xe buýt nằm ngang đường, cách xe khoảng 10 m, đúng kịch bản. Người mặc đồ nâu đi qua giữa hai bánh xe buýt. Trời xám, giống chập tối hơn là đêm. Mặt đường chỉ hơi ẩm, không thấy vệt mưa hay giọt nước, nên mưa 42 chưa hiện ra trên ảnh. Không thấy xe con phía trước và không có xe nào khác.
- Nhận xét nhãn: Box bus (vis 0,99) và person (vis 1,0) sát vật; mask bus có cả gương chiếu hậu. objects.json còn 14 đối tượng visibility 0 (11 car, 3 person) không có box. Khi xuất nhãn cần lọc các đối tượng này, không để lại dòng rỗng.
- Cần cải thiện kịch bản: Bật hạt mưa và tăng `wetness` lên khoảng 80 để mặt đường có vệt phản chiếu. Hạ mặt trời xuống khoảng −20° cho tối hẳn. Đặt xe con phía trước lệch làn để còn thấy một phần (visibility 0,3–0,6).

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Xe buýt rất gần, chiếm gần hết chiều ngang ảnh. Thân xe cắm xuyên qua tán cây (lá cây mọc trong cabin), mũi xe đâm vào tường gạch bên phải và phần đuôi lấn lên vỉa hè. Đây là lỗi spawn rõ, ngoài đời không có. Người đứng sát bánh trước. Có đèn đường, mặt đường có vệt phản chiếu nhẹ.
- Nhận xét nhãn: Box bus vis 0,94 vì cây che một phần, mask đã trừ đúng phần lá. Box person sát. Có 39 đối tượng visibility 0, trong đó 10 người, nghĩa là trong phạm vi còn nhiều người nhưng ảnh không thấy ai. Nên giữ ảnh này làm ca che khuất nhẹ nhưng gắn cờ lỗi va chạm.
- Cần cải thiện kịch bản: Kiểm tra va chạm khi spawn: bỏ vị trí nếu bounding box xe buýt giao với cây hoặc tường. Lùi xe buýt ra 12 m cho đúng khoảng cách yêu cầu.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư rộng có cột đèn và đèn giao thông, xe buýt nằm ngang chính giữa và người băng qua ngay trước xe. Bố cục đúng S-01 nhất trong lô. Trời chưa tối, mặt đường khô, không có mưa. Nền vắng, không có xe khác.
- Nhận xét nhãn: Box bus và person sát, mask khớp viền. Chỉ có 5 car visibility 0, mật độ thực tế gần như bằng 0 so với yêu cầu tối đa 40 xe và 20 người.
- Cần cải thiện kịch bản: Tăng mật độ để có xe đi ngang phía sau xe buýt và người trên vỉa hè. Bật mưa, cho mặt đường ướt.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đuôi xe buýt leo lên vỉa hè cạnh gốc cây. Người đứng trên vỉa hè sát bánh sau, không băng qua đường, nên sai ý đồ kịch bản. Bên phải có xe con màu đỏ bật đèn pha ở làn đối diện. Ánh đèn đường mạnh, trời xám.
- Nhận xét nhãn: Box bus vis 0,93, đã trừ phần thân cây che. Box person cao 123 px, sát. Car #16 (đỏ) vis 1,0, box sát, nên giữ. Có 34 đối tượng ẩn.
- Cần cải thiện kịch bản: Ràng buộc điểm spawn của người nằm trên vạch qua đường hoặc lòng đường trước xe buýt. Không đặt xe buýt chồng lên vỉa hè.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt rất gần (box rộng 713 px, gần hơn 10 m), mũi xe lấn lên vỉa hè lát gạch và chạm bồn hoa. Người đứng giữa hai bánh, nhìn về phía camera. Phía sau mũi xe có một xe màu đỏ bị che gần hết. Không thấy mưa.
- Nhận xét nhãn: Box bus và person sát. Car #4 vis 0,012, box 77×5 px là một dải mảnh nhìn qua gầm xe, nên lọc. Ngoài ra không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Đặt khoảng cách tối thiểu 10 m và kiểm tra va chạm với vỉa hè. Thêm luật lọc mặc định: visibility < 0,1 hoặc cạnh box < 20 px thì bỏ.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Ngã tư khu nhà thấp. Xe buýt nằm ngang, người đi ngang trước bánh sau xe. Đèn đường ít, ảnh khá tối, gần với 'đêm' nhất trong vài ảnh đầu. Mặt đường khô, không có mưa, cũng không có xe khác.
- Nhận xét nhãn: Box bus và person sát. Có 10 đối tượng ẩn (2 người), không có vật nào bị thiếu nhãn.
- Cần cải thiện kịch bản: Giữ mức ánh sáng này nhưng bật mưa. Thêm người thứ hai ló ra nửa người từ sau đuôi xe.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Xe buýt đậu chéo, đuôi chạm vỉa hè. Bên trái có sedan xanh đậu trên vỉa hè. Dưới gầm xe buýt thấy đèn hậu đỏ của xe phía sau hắt xuống mặt đường. Người đi ngang trước bánh trước. Mặt đường ướt có ánh đỏ phản chiếu, gần với kịch bản mưa.
- Nhận xét nhãn: Car #12 (sedan trái) vis 0,94, box sát. Car #7 vis 0,18, box 82×18 px, chỉ thấy phần đèn dưới gầm, nên lọc vì cao dưới 20 px. Box bus và person sát.
- Cần cải thiện kịch bản: Không cho xe đỗ trên vỉa hè. Có thể giữ xe phía sau xe buýt nhưng lệch sang bên để lộ khoảng 30% thân.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh trong hầm hoặc gầm cầu, đèn huỳnh quang sáng trắng, mặt đường ướt có vệt phản chiếu rõ nhất lô. Đuôi xe buýt sát cột bê tông. Người đi gần bánh sau. Ánh sáng quá sáng so với 'đêm, mặt trời −8°'.
- Nhận xét nhãn: Box bus vis 0,99, box person sát. Car #2 vis 0,03, box 38×9 px (thấy qua gầm), nên lọc. Có 18 đối tượng ẩn.
- Cần cải thiện kịch bản: Nếu giữ cảnh hầm thì ghi tag `tunnel` riêng, vì không đại diện cho đêm mưa ngoài trời. Lần sau nên giới hạn waypoint ngoài trời.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Mũi xe buýt cắm vào tường toà nhà trắng bên phải, đây là lỗi va chạm. Người băng ngang trước bánh trước. Mặt đường hơi bóng nước, trời xám, không thấy hạt mưa.
- Nhận xét nhãn: Box bus vis 0,99, box person sát. Mask bus có cả phần mũi lẽ ra nằm trong tường, nên kiểm tra lại visibility. Có 6 đối tượng ẩn.
- Cần cải thiện kịch bản: Kiểm tra va chạm khi spawn xe buýt và xoay xe song song với tim đường (yaw 90° so với làn) để không chạm nhà.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đường cong khu dân cư, xe buýt đặt chéo, đầu xe lên dải cỏ. Kính sau xe buýt bị nhòe như lỗi texture. Người đi qua trước bánh sau. Trời gần tối, có cây và nhà gỗ. Mặt đường khô.
- Nhận xét nhãn: Box bus vis 0,98, box person sát. Chỉ có 3 đối tượng ẩn, cảnh gần như vắng.
- Cần cải thiện kịch bản: Chọn điểm đặt trên đoạn đường thẳng, có làn rõ. Tăng mật độ xe và người trên vỉa hè.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường hai làn có cột đèn và tường gạch. Xe buýt nằm ngang, người băng qua giữa hai bánh. Mặt đường có lớp nước mỏng phản chiếu, khá đúng 'đêm mưa'. Không có xe khác.
- Nhận xét nhãn: Box bus và person sát. Tổng chỉ 3 đối tượng (1 ẩn), cảnh gần như trống.
- Cần cải thiện kịch bản: Giữ chất liệu mặt đường này. Thêm xe chạy ở làn đối diện để có đèn pha gây chói.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt rất gần (box rộng 680 px). Người đi ngay trước bánh sau, phần thân đè lên bánh xe. Phía sau là khu nhà có cửa cuốn. Trời xám, mặt đường khô.
- Nhận xét nhãn: Box bus vis 0,98, box person sát. Có 34 đối tượng ẩn, trong đó 13 người, đều nằm ngoài khung hoặc bị che hoàn toàn.
- Cần cải thiện kịch bản: Lùi xe buýt về 12 m. Cho một trong số những người đang ẩn sau xe đi ra để có ca 'người ló từ sau xe buýt'.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Mũi xe buýt áp vào tường đá, đèn pha hắt thành đốm sáng chói trên tường. Bánh xe hơi lơ lửng, không có bóng tiếp đất. Người đi trước bánh sau. Mặt đường có mũi tên rẽ.
- Nhận xét nhãn: Car #17 vis 0,27, box 23×29 px ở mép trái sau đuôi xe: nhỏ nhưng vừa đủ ngưỡng, giữ được và gắn `occluded`. Car #2 vis 0,03, box 80×6 px, nên lọc. Box bus và person sát.
- Cần cải thiện kịch bản: Kiểm tra va chạm với tường. Hạ xe buýt chạm đất (snap to ground) trước khi chụp.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Xe buýt đặt ngang trước tường cao, bên phải có xe con đỏ bật đèn. Người đi trước bánh sau. Có cột đèn, mặt đường khô, trời xám.
- Nhận xét nhãn: Car #14 vis 0,97, box 181×59 px bị cắt ở mép phải ảnh (x+w = 960), nên ghi `truncated`. Box bus và person sát. Có 30 đối tượng ẩn.
- Cần cải thiện kịch bản: Thêm ca xe con đỏ đi ra từ sau xe buýt cùng lúc người băng qua để có tương tác.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Mũi xe buýt áp sát tường đá bên phải. Người đứng ngay sát mũi xe, mép phải box chạm bánh trước. Mặt đường có lớp nước phản chiếu nhẹ, trời tối hơn các ảnh khác.
- Nhận xét nhãn: Box bus vis 0,98, box person sát. Có 41 đối tượng ẩn (11 người), nhiều nhất lô, nhưng ảnh không thấy ai khác.
- Cần cải thiện kịch bản: Kiểm tra va chạm và lùi xe buýt ra giữa đường. Mật độ khai báo cao mà khung hình trống, nên đặt spawn trong FOV camera.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Hai người: người #3 (đồ nâu) sát bánh trước và người #7 (nữ, áo xanh lá) đứng trên mép cỏ bên phải. Đây là ảnh hiếm có người khác ngoại hình. Đuôi xe buýt chạm vỉa hè. Khu nhà có bụi cây vàng, ghế đá, đèn đường. Mặt đường khô.
- Nhận xét nhãn: Box của bus và hai người đều sát. Person #7 cao 187 px, gần camera, vis 1,0. Có 4 đối tượng ẩn.
- Cần cải thiện kịch bản: Cho người #7 băng qua thay vì đứng yên. Tăng đa dạng ngoại hình (blueprint walker ngẫu nhiên).

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Xe buýt rất gần (box 656×298 px), thân xe nghiêng, bánh trước nhấc khỏi mặt đường. Người đi qua sau bánh sau. Tường gạch thấp bên phải, mặt đường khô.
- Nhận xét nhãn: Box bus vis 0,98, box person sát. Tổng chỉ 3 đối tượng, cảnh vắng.
- Cần cải thiện kịch bản: Snap xe buýt xuống mặt đường và lùi ra 10–12 m.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Bố cục chuẩn: xe buýt nằm ngang, người đi qua ở giữa, mặt đường có mũi tên chuyển hướng. Bên phải có hàng rào gỗ và cây. Mặt đường hơi ẩm nhưng không có mưa.
- Nhận xét nhãn: Box bus (vis 0,99, rộng 726 px) và person sát. Có 26 đối tượng ẩn.
- Cần cải thiện kịch bản: Bật mưa và vệt nước trên kính camera để ảnh khác biệt với ảnh khô.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư khu phố cũ có đèn tín hiệu đỏ. Bánh xe buýt lơ lửng, không có bóng tiếp đất. Người đứng quay nghiêng ngay trước bánh trước. Trời xám, mặt đường khô.
- Nhận xét nhãn: Box person hẹp (27×126 px) vì người quay nghiêng, vẫn sát. Box bus sát. Có 4 đối tượng ẩn.
- Cần cải thiện kịch bản: Snap xe buýt xuống đất. Đổi hướng đi của người để có cả góc chính diện.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Cảnh dưới đường ray trên cao. Mũi xe buýt cắm vào trụ bê tông, bánh sau lơ lửng. Người đi trước bánh trước. Mặt đường hơi bóng, trời tối nhưng nhiều đèn.
- Nhận xét nhãn: Box bus vis 0,99 và box person sát. Mask bus có thể đang tính cả phần mũi nằm trong trụ. Có 14 đối tượng ẩn.
- Cần cải thiện kịch bản: Kiểm tra va chạm với trụ và snap xuống đất.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Xe buýt nằm ngang ở ngã tư rộng, người đi trước bánh sau. Bên trái có xe con đen bật đèn pha, bị đuôi xe buýt che một phần. Đây là ca đa vật thể tốt. Trời xám, mặt đường khô.
- Nhận xét nhãn: Car #4 vis 0,58, box 129×77 px, nên giữ và gắn `occluded`. Car #2 vis 0,001, box 6×2 px, phải lọc. Box bus và person sát.
- Cần cải thiện kịch bản: Giữ cấu hình này. Bật mưa và cho xe con đen di chuyển để có ca xe ló ra từ sau xe buýt.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm, cột bê tông lớn che đuôi xe buýt (vis 0,86). Nửa trái ảnh rất tối, đèn trần hắt sáng. Người đi trước bánh trước. Không có mưa vì ở trong hầm.
- Nhận xét nhãn: Box bus bắt đầu từ mép cột, đúng phần nhìn thấy. Box person sát. Có 19 đối tượng ẩn.
- Cần cải thiện kịch bản: Giữ làm ca che khuất bởi kết cấu, nhưng gắn tag `tunnel` và không tính vào 'đêm mưa'.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Khu nhà kho, ánh sáng rất sáng như ban ngày, mặt đường có vệt phản chiếu. Xe buýt nằm ngang, người đi qua giữa. Mép phải có một vật tối (thùng rác) bị cắt.
- Nhận xét nhãn: Box bus và person sát. Tổng 3 đối tượng, không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Ánh sáng không khớp 'mặt trời −8°'. Lần sau nên giảm cường độ đèn khu vực hoặc chọn waypoint khác.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Ca khó: trong bãi đỗ ngầm, cột bê tông che giữa xe buýt (vis 0,66). Người đứng ở chân cột trong bóng tối, gần như hoà vào nền. Bánh trước lơ lửng.
- Nhận xét nhãn: Box bus bao cả hai phần nhìn thấy ở hai bên cột, đúng quy tắc. Person vis 1,0 nhưng độ tương phản cực thấp; nên giữ và gắn cờ `low_light`, không lọc.
- Cần cải thiện kịch bản: Giữ làm ca hiếm. Thêm vài frame người bước ra khỏi bóng cột để có chuỗi.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Ảnh tối nhất, gần 'đêm' nhất. Có vạch kẻ cho người đi bộ phía trước. Xe buýt nằm sau vạch, người đi trước bánh trước. Sau mũi xe có xe đỏ bị che một phần, dưới gầm có ánh đèn đỏ.
- Nhận xét nhãn: Car #6 vis 0,46, box 57×36 px, nên giữ và gắn `occluded`. Car #2 vis 0,002, box 3×3 px, phải lọc. Box bus và person sát.
- Cần cải thiện kịch bản: Đây là cấu hình nên nhân rộng: ánh sáng tối, có vạch qua đường. Đặt người lên vạch và thêm mưa.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới đường ray trên cao, nhiều đèn vàng. Xe buýt nằm ngang, bánh trước lơ lửng. Người đi giữa hai bánh. Mặt đường có lớp nước mỏng.
- Nhận xét nhãn: Car #4 box 9×4 px ở xa bên trái, quá nhỏ (dưới 20 px), nên lọc. Box bus và person sát.
- Cần cải thiện kịch bản: Snap xe buýt xuống đất. Thêm xe chạy dưới gầm cầu để tăng mật độ.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Ngõ hẹp giữa hai tường: tường tối bên trái che đuôi xe buýt (vis 0,80). Người đứng ở đuôi xe trong vùng tối, khó nhận ra. Mặt đường ướt có đốm sáng phản chiếu.
- Nhận xét nhãn: Box bus bắt đầu từ mép tường, đúng phần nhìn thấy. Person vis 1,0 nhưng nằm trong vùng tối; giữ và gắn `low_light`. Có 12 đối tượng ẩn.
- Cần cải thiện kịch bản: Ca khó tốt. Thêm đèn pha xe ego chiếu vào để có biến thể sáng/tối của cùng tình huống.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Có hai người: người #3 đứng sát mũi xe buýt, người #29 (áo kẻ ca rô) đứng trên vỉa hè xa bên phải. Bánh xe buýt lơ lửng. Khu nhà cao tầng, mặt đường khô.
- Nhận xét nhãn: Person #29 box 40×92 px, vis 1,0, giữ. Box bus và person #3 sát. Có 35 đối tượng ẩn.
- Cần cải thiện kịch bản: Cho người #29 cũng băng qua đường để có ca nhiều người. Snap xe buýt xuống đất.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Đường rộng có đèn tín hiệu và cột đèn. Xe buýt lơ lửng, bánh không chạm đất. Người đi trước bánh sau. Trời xám, mặt đường khô.
- Nhận xét nhãn: Box bus và person sát. Có 10 đối tượng ẩn.
- Cần cải thiện kịch bản: Snap xe buýt xuống đất và bật mưa.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Mũi xe buýt áp vào tường đá, đèn pha hắt đốm sáng lên tường. Người đi trước bánh trước. Có cột đèn bên trái, mặt đường khô.
- Nhận xét nhãn: Car #2 vis 0,09, box 81×11 px dưới gầm xe, nên lọc. Box bus và person sát. Có 34 đối tượng ẩn.
- Cần cải thiện kịch bản: Kiểm tra va chạm với tường, lùi xe buýt ra giữa đường.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: 1) **Mưa và ánh sáng không đạt S-01**: không ảnh nào thấy hạt mưa; chỉ khoảng 1/3 ảnh có mặt đường ướt phản chiếu (08, 11, 15, 22, 23, 26, 27). Trời xám như chập tối, nhiều ảnh trong hầm hoặc khu nhà kho sáng như ban ngày (08, 22, 23, 24). 2) **Lỗi đặt xe buýt**: mũi xe cắm vào tường, cây hoặc trụ (02, 09, 13, 15, 20, 30), lấn vỉa hè (02, 04, 05, 07), bánh lơ lửng không có bóng tiếp đất (13, 17, 19, 20, 24, 26, 28, 29); một số ảnh xe quá gần, dưới 10 m (02, 05, 12, 17). 3) **Thiếu đa dạng và mật độ**: cả 30 ảnh người chính là cùng một mẫu (đồ nâu), chỉ 16 và 28 có thêm người khác; xe buýt luôn cùng mẫu, cùng hướng, đầu quay sang phải. Trung bình mỗi ảnh chỉ 2–3 vật thể nhìn thấy dù objects.json có tới 43 đối tượng, các đối tượng còn lại đều visibility 0. Về nhãn: box và mask sát vật. Cần lọc box quá nhỏ hoặc nhìn qua gầm (car #2 ở 08, 13, 21, 25, 30; car #4 ở 05, 26; car #7 ở 07) và các dòng visibility 0.
- Tình huống còn thiếu: Người ló ra một phần từ sau xe buýt (visibility 0,2–0,7): kịch bản có nói nhưng không có ảnh nào. Không thấy xe con phía trước. Chưa có trẻ em, người mặc áo mưa, cầm ô hay đi xe máy. Chưa có đèn pha xe đối diện gây chói. Chưa có người trên vạch qua đường. Chưa có góc xe buýt nghiêng hoặc đang chạy.
- Đề xuất kịch bản cho lần chạy sau: Giữ Town03 và seed nhưng: (a) mưa 80, `wetness` 80, `precipitation_deposits` 60, mặt trời −20°; (b) spawn xe buýt có kiểm tra va chạm và snap xuống đất, khoảng cách 10–12 m, yaw ngẫu nhiên 70–110°; (c) 3–5 người đi bộ với blueprint ngẫu nhiên (có trẻ em), trong đó ít nhất 1 người đi ra từ sau xe buýt với visibility 0,2–0,7; (d) xe con phía trước lệch làn để lộ 30–60%; xe đối diện bật đèn pha; (e) bỏ waypoint trong hầm, hoặc gắn tag riêng; (f) khi xuất nhãn, lọc visibility < 0,1, cạnh box < 20 px và các dòng không có box.
