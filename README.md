# computer-vision-demos

[![tests](https://github.com/EmirhanSaral1903/computer-vision-demos/actions/workflows/tests.yml/badge.svg)](https://github.com/EmirhanSaral1903/computer-vision-demos/actions/workflows/tests.yml)

Webcam ile çalışan gerçek zamanlı görüntü işleme projeleri. Her klasörün kendi README'si vardır ve tek başına çalışır.

| Proje | Ne yapar | Teknoloji |
|---|---|---|
| [`hand_tracking/`](hand_tracking/) | El takibi: görsel efektler, havada yazı, balon oyunu, elle fare kontrolü | OpenCV, MediaPipe |
| [`uav_tracker/`](uav_tracker/) | Nesne tespiti ve takibi: hedef kilitleme, HUD arayüzü, video ve CSV kaydı | YOLOv8, ByteTrack, OpenCV |

`uav_tracker`, önceden ayrı bir depo olan `takip`'ten commit geçmişiyle taşındı; model ağırlıkları geçmişten çıkarıldı.
