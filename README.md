# BambangShop Publisher App
Tutorial and Example for Advanced Programming 2024 - Faculty of Computer Science, Universitas Indonesia

---

## About this Project
In this repository, we have provided you a REST (REpresentational State Transfer) API project using Rocket web framework.

This project consists of four modules:
1.  `controller`: this module contains handler functions used to receive request and send responses.
    In Model-View-Controller (MVC) pattern, this is the Controller part.
2.  `model`: this module contains structs that serve as data containers.
    In MVC pattern, this is the Model part.
3.  `service`: this module contains structs with business logic methods.
    In MVC pattern, this is also the Model part.
4.  `repository`: this module contains structs that serve as databases and methods to access the databases.
    You can use methods of the struct to get list of objects, or operating an object (create, read, update, delete).

This repository provides a basic functionality that makes BambangShop work: ability to create, read, and delete `Product`s.
This repository already contains a functioning `Product` model, repository, service, and controllers that you can try right away.

As this is an Observer Design Pattern tutorial repository, you need to implement another feature: `Notification`.
This feature will notify creation, promotion, and deletion of a product, to external subscribers that are interested of a certain product type.
The subscribers are another Rocket instances, so the notification will be sent using HTTP POST request to each subscriber's `receive notification` address.

## API Documentations

You can download the Postman Collection JSON here: https://ristek.link/AdvProgWeek7Postman

After you download the Postman Collection, you can try the endpoints inside "BambangShop Publisher" folder.
This Postman collection also contains endpoints that you need to implement later on (the `Notification` feature).

Postman is an installable client that you can use to test web endpoints using HTTP request.
You can also make automated functional testing scripts for REST API projects using this client.
You can install Postman via this website: https://www.postman.com/downloads/

## How to Run in Development Environment
1.  Set up environment variables first by creating `.env` file.
    Here is the example of `.env` file:
    ```bash
    APP_INSTANCE_ROOT_URL="http://localhost:8000"
    ```
    Here are the details of each environment variable:
    | variable              | type   | description                                                |
    |-----------------------|--------|------------------------------------------------------------|
    | APP_INSTANCE_ROOT_URL | string | URL address where this publisher instance can be accessed. |
2.  Use `cargo run` to run this app.
    (You might want to use `cargo check` if you only need to verify your work without running the app.)

## Mandatory Checklists (Publisher)
-   [ ] Clone https://gitlab.com/ichlaffterlalu/bambangshop to a new repository.
-   **STAGE 1: Implement models and repositories**
    -   [ ] Commit: `Create Subscriber model struct.`
    -   [ ] Commit: `Create Notification model struct.`
    -   [ ] Commit: `Create Subscriber database and Subscriber repository struct skeleton.`
    -   [ ] Commit: `Implement add function in Subscriber repository.`
    -   [ ] Commit: `Implement list_all function in Subscriber repository.`
    -   [ ] Commit: `Implement delete function in Subscriber repository.`
    -   [ ] Write answers of your learning module's "Reflection Publisher-1" questions in this README.
-   **STAGE 2: Implement services and controllers**
    -   [ ] Commit: `Create Notification service struct skeleton.`
    -   [ ] Commit: `Implement subscribe function in Notification service.`
    -   [ ] Commit: `Implement subscribe function in Notification controller.`
    -   [ ] Commit: `Implement unsubscribe function in Notification service.`
    -   [ ] Commit: `Implement unsubscribe function in Notification controller.`
    -   [ ] Write answers of your learning module's "Reflection Publisher-2" questions in this README.
-   **STAGE 3: Implement notification mechanism**
    -   [ ] Commit: `Implement update method in Subscriber model to send notification HTTP requests.`
    -   [ ] Commit: `Implement notify function in Notification service to notify each Subscriber.`
    -   [ ] Commit: `Implement publish function in Program service and Program controller.`
    -   [ ] Commit: `Edit Product service methods to call notify after create/delete.`
    -   [ ] Write answers of your learning module's "Reflection Publisher-3" questions in this README.

## Your Reflections
This is the place for you to write reflections:

### Mandatory (Publisher) Reflections

#### Reflection Publisher-1
1. Dalam Observer pattern, Subscriber biasanya didefinisikan sebagai interface (atau trait dalam Rust) agar publisher tidak bergantung pada implementasi konkret dari subscriber. Dengan adanya trait, kita bisa memiliki berbagai jenis subscriber dengan perilaku berbeda tetapi tetap mengikuti kontrak/template yang sama. Pada kasus BambangShop, jika sistem hanya memiliki satu jenis subscriber dengan struktur dan perilaku yang seragam, maka penggunaan satu struct saja sebenarnya sudah cukup. Namun, jika ingin membuat sistem lebih fleksibel dan scalable ke depannya, maka penggunaan trait tetap diperlukan.

2. Penggunaan Vec (list) sebenarnya cukup jika hanya digunakan untuk menyimpan kumpulan subscriber dan tidak membutuhkan pencarian yang kompleks atau akses berdasarkan key tertentu. Namun, karena id pada Program dan url pada Subscriber bersifat unik, maka struktur data seperti map/dictionary yang digunakan. Dengan menggunakan DashMap, kita bisa menyimpan data dalam bentuk key-value sehingga pencarian, penambahan, dan penghapusan data menjadi lebih efisien. Selain itu, DashMap juga mendukung akses secara concurrent (multi-threaded).

3. Singleton pattern hanya menjamin bahwa hanya ada satu instance dari SUBSCRIBERS, tetapi tidak menjamin thread safety. Masalah utama di sini adalah akses bersamaan (concurrent access), bukan sekadar jumlah instance. Tanpa mekanisme seperti Mutex, RwLock, atau struktur khusus, Singleton tetap bisa menyebabkan race condition. DashMap sudah menyediakan thread-safe HashMap tanpa perlu mengatur locking manual, sehingga lebih aman dan praktis.


#### Reflection Publisher-2
1. Pemisahan antara Model, Service, dan Repository dilakukan untuk menerapkan prinsip separation of concerns dan meningkatkan maintainability. Model dalam MVC memang mencakup data dan logika bisnis, namun jika semua tanggung jawab tersebut digabungkan dalam satu komponen, maka kode akan menjadi sulit dikelola dan diuji. Dengan memisahkan Repository sebagai pengelola akses data dan Service sebagai pengelola logika bisnis, setiap komponen memiliki tanggung jawab yang jelas, sehingga perubahan pada satu bagian tidak berdampak besar pada bagian lain. Selain itu, pendekatan ini juga mempermudah unit test dan meningkatkan skalabilitas sistem.

2. Jika hanya menggunakan Model tanpa pemisahan ke dalam Service dan Repository, maka setiap model seperti Program, Subscriber, dan Notification akan menangani terlalu banyak tanggung jawab sekaligus, mulai dari penyimpanan data hingga logika bisnis. Hal ini dapat menyebabkan kompleksitas kode meningkat secara signifikan karena adanya ketergantungan yang erat antar model, misalnya ketika satu model harus langsung mengakses atau memodifikasi model lain. Sehingga, kode menjadi sulit dipahami, diuji, dan dikembangkan lebih lanjut.

3. Saya telah mengeksplorasi sedikit penggunaan Postman dan menemukan bahwa alat ini sangat membantu dalam proses pengujian API yang sedang dikembangkan. Dengan Postman, saya dapat dengan mudah mengirim berbagai jenis HTTP request, mengatur parameter, serta melihat respons secara langsung tanpa perlu membuat antarmuka pengguna terlebih dahulu. Fitur pemilihan tipe http request membuat saya tertarik karena adanya banyak tipe yang bisa dipilih dan saya yakin akan berguna dalam tugas kelompok saya.


#### Reflection Publisher-3
1. Pada tutorial ini, variasi Observer Pattern yang digunakan adalah Push model, di mana publisher secara langsung mengirimkan data atau notifikasi kepada setiap subscriber saat terjadi suatu event.

2. Jika menggunakan Pull model, di mana subscriber harus mengambil data sendiri dari publisher, terdapat beberapa keuntungan seperti fleksibilitas dalam menentukan data apa yang dibutuhkan oleh masing-masing subscriber serta pengurangan beban pengiriman data yang tidak diperlukan. Namun, kekurangannya adalah meningkatnya kompleksitas implementasi karena subscriber harus mengetahui cara mengakses data dari publisher, serta berpotensi menambah latency akibat adanya proses permintaan tambahan.

3. Jika tidak menggunakan multi-threading dalam proses notifikasi, maka pengiriman notifikasi ke setiap subscriber akan dilakukan secara sequential, yaitu satu per satu. Hal ini dapat menyebabkan penurunan performa, terutama jika jumlah subscriber banyak atau terdapat subscriber yang lambat dalam merespons. Akibatnya, seluruh proses notifikasi bisa terhambat hanya karena satu subscriber, sehingga meningkatkan waktu tunggu secara keseluruhan.