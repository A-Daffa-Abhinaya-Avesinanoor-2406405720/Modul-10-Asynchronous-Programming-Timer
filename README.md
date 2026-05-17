## Experiment 1.2

Menambahkan `println!("...");` tepat setelah spawner, outputnya keluar lebih dulu karena `spawner.spawn(...)` hanya menjadwalkan async task ke queue executor, bukan langsung menjalankan isi `async` block. Baris `println` tersebut berada di alur sinkron `main`, sehingga langsung dieksekusi setelah task dimasukkan ke queue. Isi task async seperti `howdy!` baru berjalan ketika `executor.run()` dipanggil dan executor mulai melakukan `poll` terhadap task. Future di Rust bersifat lazy: future baru benar-benar berjalan saat dijalankan oleh executor.
![alt text](images/image.png)

## Experiment 1.3

Saat program dijalankan dengan `drop(spawner)`, output `spawning task`, `howdy!`, dan `done!` tetap muncul seperti biasa, lalu program selesai. Saat `drop(spawner)` dihapus atau dikomentari, output task tetap muncul sampai `done!`, tetapi program tidak berhenti dan terminal terus menunggu. Hal ini terjadi karena `executor.run()` memakai `ready_queue.recv()` di dalam loop. Fungsi `recv()` baru berhenti jika semua pengirim task sudah ditutup. `drop(spawner)` menutup pengirim utama, sehingga setelah semua task selesai tidak ada lagi sender dan executor bisa keluar dari loop. Jika `spawner` tidak di-drop, sender masih dianggap ada, jadi executor terus menunggu task baru walaupun sebenarnya tidak ada task lagi.
- with drop(spawner) 

![alt text](images/image1.png)

- without drop(spawner)

![alt text](images/image2.png)
