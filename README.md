# Bài tập 9.1: Navigation + Context + AsyncStorage

## Mô tả bài tập
Ứng dụng React Native sử dụng:
- **Stack Navigation**
- **Bottom Tab Navigation**
- **Context API**
- **AsyncStorage** (lưu trạng thái đăng nhập offline)

## Chức năng chính
- Sử dụng **Context API** quản lý trạng thái `isLoggedIn`
- Điều hướng bằng **Stack Navigator**:
  - Auth Stack: SignIn, SignUp, ForgotPassword
  - Main Stack: chứa Bottom Tab
- **Bottom Tab Navigation**:
  - Home (Explorer)
  - Profile (Account)
- Đăng nhập thành công → chuyển sang Home
- Sign Out → quay lại màn hình đăng nhập
- Lưu trạng thái đăng nhập bằng **AsyncStorage**

## Hình ảnh demo

### Màn hình đăng nhập
<img width="870" height="1883" alt="image" src="https://github.com/user-attachments/assets/2c9bb9f4-a43b-4856-80ee-ce16a7653508" />

### Màn hình Home
<img width="870" height="1883" alt="image" src="https://github.com/user-attachments/assets/efd9ae1c-81c9-49f4-9dab-6fb3e7ae0a9a" />

### Màn hình Profile
<img width="870" height="1883" alt="image" src="https://github.com/user-attachments/assets/25ca98b9-2b57-4002-b430-b95a4b83e42f" />
