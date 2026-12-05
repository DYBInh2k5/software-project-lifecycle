# Vai trò: Mobile Developer

## Tổng quan
Mobile Developer xây dựng ứng dụng di động cho Android và/hoặc iOS. Kết nối API backend tương tự Frontend Web nhưng có thêm những thách thức riêng: quản lý offline mode, push notification, camera, GPS, và sự đa dạng thiết bị.

---

## Công nghệ phổ biến

| Công nghệ | Mô tả | Khi dùng |
|-----------|-------|---------|
| React Native | 1 codebase → Android + iOS | Dự án cần tốc độ, không yêu cầu performance cực cao |
| Flutter (Dart) | 1 codebase → Android + iOS + Web | UI phức tạp, performance tốt |
| Native Android (Kotlin) | Chỉ Android | Cần tối ưu cho Android |
| Native iOS (Swift) | Chỉ iOS | Cần tối ưu cho iOS |

---

## Công việc chi tiết

### 1. Setup project

```
□ Cấu hình build cho Android (gradle)
□ Cấu hình build cho iOS (Xcode)
□ Cấu hình environment (dev/staging/prod)
□ Cấu hình code signing (certificate cho iOS)
□ Cấu hình CI/CD cho mobile (Fastlane, Bitrise...)
□ Setup crash reporting (Firebase Crashlytics)
□ Setup analytics (Firebase Analytics)
□ Setup push notification (FCM, APNs)
```

### 2. Phát triển màn hình

```
Tương tự Frontend Web nhưng thêm:
- Navigation giữa các màn hình (Stack, Tab, Drawer)
- Keyboard avoidance (form không bị keyboard che)
- Safe area (notch, home indicator)
- Gesture handling
- Native modules (camera, GPS, biometric...)
```

### 3. Offline mode

```javascript
// Lưu dữ liệu offline với AsyncStorage / SQLite
const saveProductsOffline = async (products) => {
  await AsyncStorage.setItem('products_cache', JSON.stringify({
    data: products,
    timestamp: Date.now()
  }));
};

const getProducts = async () => {
  const isConnected = await NetInfo.fetch();
  
  if (isConnected.isConnected) {
    try {
      const products = await api.getProducts();
      await saveProductsOffline(products);
      return products;
    } catch {
      return getProductsFromCache();
    }
  } else {
    return getProductsFromCache();
  }
};
```

### 4. Push Notification

```javascript
// Setup Firebase Cloud Messaging
import messaging from '@react-native-firebase/messaging';

// Xin quyền notification
const requestPermission = async () => {
  const authStatus = await messaging().requestPermission();
  const enabled = authStatus === messaging.AuthorizationStatus.AUTHORIZED;
  return enabled;
};

// Lấy token để backend gửi notification
const getToken = async () => {
  const token = await messaging().getToken();
  await api.saveDeviceToken(token);
};

// Nhận notification khi app đang mở
messaging().onMessage(async (message) => {
  showInAppNotification(message.notification);
});
```

### 5. Test trên thiết bị thực

```
Android:
□ Test trên Android 10, 11, 12, 13 (ít nhất 2 phiên bản)
□ Test trên màn hình nhỏ (5") và lớn (6.7")
□ Test performance trên thiết bị cũ / mid-range

iOS:
□ Test trên iOS 15, 16, 17
□ Test trên iPhone SE (màn nhỏ) và iPhone Pro Max (màn lớn)
□ Test notch, Dynamic Island
```

### 6. Submit lên App Store / Google Play

```
Chuẩn bị:
□ App icon đủ kích thước
□ Screenshots cho Store
□ App description
□ Privacy policy URL
□ Build release (ký certificate)

Google Play:
□ Upload APK/AAB
□ Chọn track (internal → alpha → beta → production)
□ Điền form review

Apple App Store:
□ Archive trong Xcode
□ Upload qua Transporter
□ Điền App Store Connect
□ Submit for review (thường 1-3 ngày)
```

---

## Những điểm khác biệt so với Web

| Vấn đề | Web | Mobile |
|--------|-----|--------|
| Cập nhật | Tức thì | Phải qua Store review |
| Offline | Ít quan trọng hơn | Phải xử lý offline mode |
| Performance | Đủ máy user đủ mạnh | Nhiều thiết bị yếu |
| Screen size | Responsive CSS | SafeArea, nhiều form factor |
| Navigation | URL routing | Stack navigation |
| Camera/GPS | Web API (giới hạn) | Full native access |
| Background | Không có | Background tasks (hạn chế) |

---

## Checklist trước khi release

```
□ Test trên iOS và Android
□ Test offline mode
□ Test push notification
□ Test deep link
□ Không có crash khi test
□ Màn hình tải lần đầu < 3 giây
□ App size hợp lý (< 50MB lý tưởng)
□ Không có memory leak
□ Privacy policy cập nhật
□ App icon và splash screen đúng
```
