## Experiment 1.2

Menambahkan `println!("...");` tepat setelah spawner, outputnya keluar lebih dulu karena `spawner.spawn(...)` hanya menjadwalkan async task ke queue executor, bukan langsung menjalankan isi `async` block. Baris `println` tersebut berada di alur sinkron `main`, sehingga langsung dieksekusi setelah task dimasukkan ke queue. Isi task async seperti `howdy!` baru berjalan ketika `executor.run()` dipanggil dan executor mulai melakukan `poll` terhadap task. Future di Rust bersifat lazy: future baru benar-benar berjalan saat dijalankan oleh executor.
![alt text](images/image.png)