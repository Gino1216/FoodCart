# FoodCart

Ứng dụng Android đặt đồ ăn trực tuyến, viết bằng Kotlin. Người dùng có thể tìm quán gần mình, xem thực đơn, đặt món và theo dõi đơn hàng.

FoodCart là bản fork của [dinhlockt02/FoodShoppingApp](https://github.com/dinhlockt02/FoodShoppingApp), đồ án của nhóm sinh viên UIT.

## Đặt vấn đề
 - Ngày nay, việc đặt đồ ăn thông qua Internet diễn ra rất phổ biến, đặc biệt sau đại dịch Covid-19, mọi người đã quen với việc đặt đồ ăn ở trên mạng, thông qua các ứng dụng đặt đồ ăn như GrabFood, Baemin, … Tuy nhiên, việc đặt đồ ăn qua các nền tảng có một số bất cập như cửa hàng phụ thuộc vào dịch vụ giao hàng của các nền tảng này, không tự chủ việc giao đồ ăn, phụ thuộc vào hệ thống thanh toán của nền tảng, ví như Grabfood cần sử dụng ví Moca. Ngoài ra, các nền tảng này có chi phí trung gian cao và có xu hướng phát triển ở vùng đô thị lớn, nên một số vùng ngoại tỉnh, hoặc xa trung tâm như làng đại học, các tỉnh và miền quê, việc đặt và giao đồ ăn chủ yếu vẫn thông qua mạng xã hội hoặc điện thoại.
 - Từ những vấn đề trên, nhóm thực hiện đề tài với mong muốn xây dựng một ứng dụng đặt đồ ăn mang nhiều quyền tự chủ hơn cho cửa hàng, đồng thời hướng tới đối tượng đặt đồ ăn là sinh viên, đặc biệt là sinh viên ở làng đại học, khi việc đặt đồ ăn chủ yếu thông qua gọi điện thoại, mạng xã hội … dẫn đến việc đặt đồ ăn rất khó khăn và không thể quản lý. Ứng dụng sẽ đứng dưới vai trò như một chợ tập trung và là trung gian nhằm kết nối người mua và cửa hàng. Thông qua ứng dụng, người dùng có thể tìm kiếm nhiều cửa hàng ở xung quanh mình và cửa hàng cũng sẽ dễ dàng tiếp cận khách hàng hơn, tự chủ trong việc thanh toán và giao hàng.
## Chức năng ứng dụng
### Đăng nhập
 - <img src=readmeImg/Picture1.png width=300 height=580 />
### Đăng ký
 - <img src=readmeImg/Picture2.png width=300 height=580 />
### Quên mật khẩu
 - <img src=readmeImg/Picture3.png width=300 height=580 />
### Màn hình trang chủ
 - <img src=readmeImg/home.png width=300 height=580 />
### Tìm kiếm cửa hàng
 - <img src=readmeImg/search.png width=300 height=580 />
### Hiển thị danh sách cửa hàng theo các tiêu chí
 - Danh mục sản phẩm
  - <img src=readmeImg/category.png width=300 height=580 />
 - Bộ lọc
  - <img src=readmeImg/popularEatery.jpg width=300 height=580 />
### Hiển thị chi tiết thông tin cửa hàng
 - <img src=readmeImg/detailEatery.png width=300 height=580 />
 - <img src=readmeImg/addressEatery.png width=300 height=580 />
### Thêm sản phẩm vào giỏ hàng
 - <img src=readmeImg/addToBag.png width=300 height=580 />
### Hiển thị danh sách đơn hàng theo trạng thái
 - Upcoming
  - <img src=readmeImg/upcoming.png width=300 height=580 />
 - Ongoing
  - <img src=readmeImg/ongoing.png width=300 height=580 />
 - History
  - <img src=readmeImg/history.png width=300 height=580 />
 - Chi tiết đơn hàng
  - <img src=readmeImg/detailDH.png width=300 height=580 />
### Hiển thị danh sách nhà hàng người dùng đã lưu
 - <img src=readmeImg/saved.png width=300 height=580 />
### Hiển thị giỏ hàng của người dùng
 - <img src=readmeImg/bag.png width=300 height=580 />
 - Chi tiết giỏ hàng
  - <img src=readmeImg/gioHangDetail.png width=300 height=580 />
### Giao diện cài đặt chung
 - <img src=readmeImg/information.png width=300 height=580 />
 - Thông tin chi tiết người dùng
  - <img src=readmeImg/profile.png width=300 height=580 />
 - Thông tin ứng dụng
  - <img src=readmeImg/aboutUs.png width=300 height=580 />
## Yêu cầu thiết bị
- Android
  - minSdkVersion: 23.0
  - targetSdkVersion: 32.0
  - Gradle: 7.2

## Công nghệ và thư viện
- Công nghệ
  - Ngôn ngữ: Kotlin
  - Database: [Firebase](https://firebase.google.com/)
- Thư viện
  - [Material](https://material.io/components/snackbars/android)
  - [Android Image Crop](https://github.com/CanHub/Android-Image-Cropper)
  - [Timber](https://github.com/JakeWharton/timber)

## Database
 - <img src=readmeImg/Screen%20Shot%202022-06-14%20at%2021.38.29.png width=580 height=316 />

## Sơ đồ kiến trúc
 - <img src=readmeImg/Picture1.gif width=600 height=466 />


## App dành cho cửa hàng
 - [FoodShoppingAppAdmin](https://github.com/phuquang147/FoodShoppingAppAdmin)

## License
[README của dự án gốc](https://github.com/dinhlockt02/FoodShoppingApp#license) ghi giấy phép MIT.
