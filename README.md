# Zen Tower (Xếp gạch tàng hình)

Game mobile phong cách thiền tối giản, gameplay gây áp lực tinh thần cực lớn.

## Cách chơi
- Tap để thả gạch, căn chỉnh khớp với khối bên dưới.
- Gạch sẽ mờ dần và biến mất, chỉ hiện lại trong 0.5s mỗi 2-3s.
- Càng lên cao, tốc độ và độ khó càng tăng.

## Cài đặt & chạy thử
```sh
npm install
npm start
```

## Thư viện sử dụng
- React Native (Expo)
- react-native-reanimated
- expo-av
- react-native-gesture-handler
- expo-linear-gradient

## Cấu trúc thư mục
- /assets: Âm thanh, hình ảnh
- /components: Block, Tower, FocusMeter
- /screens: Start, Game, GameOver
- /utils: Logic gameplay
