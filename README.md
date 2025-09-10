# PBO Post Test 1
# Fathinatuz Zaina (2409116016)
## Deskripsi
Program ini dibuat guna untuk mengelola data pendonor darah.
Dengan program ini, pengguna dapat melakukan operasi dasar CRUD (Create, Read, Update, Delete) pada data pendonor darah, meliputi:
1. Menambahkan data pendonor baru.
2. Menampilkan daftar pendonor yang sudah tersimpan.
3. Mengupdate data pendonor tertentu.
4. Menghapus data pendonor.
5. Keluar dari program.

## Alur Program
Program dimulai dengan menampilkan menu utama berupa pilihan:
1. Menambah Data Pendonor
2. Menampilkan Data Pendonor
3. Update Data Pendonor
4. Hapus Data Pendonor
5. Keluar

Pengguna memilih menu dengan memasukkan angka (1–5). Input ini diproses menggunakan struktur switch-case.

<img width="769" height="196" alt="Screenshot 2025-09-10 224907" src="https://github.com/user-attachments/assets/5102a46e-39dc-4400-953b-178da8a6ebb0" />

Menu 1 (Menambahkan Data Pendonor):
1. Program meminta pengguna memasukkan nama, umur, dan golongan darah.
2. Data baru disimpan dalam ArrayList<Donor> menggunakan constructor Donor.
3. Program menampilkan pesan bahwa data berhasil ditambahkan.

<img width="540" height="146" alt="image" src="https://github.com/user-attachments/assets/7a0aac82-0959-4e3b-8380-fbe571de1fda" />

Menu 2 (Tampilkan Data):
1. Program mengecek apakah daftar donor kosong atau tidak.
2. Jika kosong, muncul pesan belum ada data.

<img width="457" height="123" alt="image" src="https://github.com/user-attachments/assets/b0ef8134-df95-4f31-ac79-51addc5f532f" />

Jika ada data, program menampilkan seluruh daftar donor beserta nama, umur, dan golongan darah.

<img width="753" height="120" alt="image" src="https://github.com/user-attachments/assets/03a1273d-83ad-4450-8000-c8a577d27769" />

Menu 3 (Update Data):
Program menampilkan daftar donor yang ada.
   
<img width="336" height="100" alt="image" src="https://github.com/user-attachments/assets/c8713226-c79c-46f5-860d-1f743b7172bc" />

Pengguna memilih nomor data donor yang ingin diperbarui.

<img width="509" height="34" alt="image" src="https://github.com/user-attachments/assets/3b07ed36-fb8c-432e-a699-d616cd1ff42b" />

Jika nomor valid, pengguna diminta memasukkan nama, umur, dan golongan darah baru.

<img width="443" height="81" alt="image" src="https://github.com/user-attachments/assets/89cc1fe5-3043-4163-9d50-a9870056de6c" />

Data donor diperbarui di ArrayList dengan data yang baru.

Menu 4 (Hapus Data):
Program menampilkan daftar donor yang ada.

<img width="306" height="107" alt="image" src="https://github.com/user-attachments/assets/8f8f0e63-e302-4ea1-a70d-9eb87f2cc162" />

Pengguna memilih nomor data donor yang ingin dihapus.

<img width="517" height="52" alt="image" src="https://github.com/user-attachments/assets/3e8f7be7-edfb-4ffe-9f8c-3c04a33a6cf3" />

Jika nomor valid, data tersebut dihapus dari ArrayList.

Menu 5 (Keluar):
Program menampilkan pesan terima kasih dan perulangan berhenti.

<img width="817" height="130" alt="image" src="https://github.com/user-attachments/assets/85d6d5c3-041a-44e9-b5bc-29e959fb856c" />

## Source Code
    /*
     * Click nbfs://nbhost/SystemFileSystem/Templates/Licenses/license-default.txt to change this license
     */
    
    package com.mycompany.donor;
    
    import java.util.ArrayList;
    import java.util.Scanner;
    class Donor {
        String nama;
        int umur;
        String golDarah;
    
        public Donor(String nama, int umur, String golDarah) {
            this.nama = nama;
            this.umur = umur;
            this.golDarah = golDarah;
        }
    }
    
    public class Main {
        public static void main(String[] args) {
            ArrayList<Donor> daftarDonor = new ArrayList<>();
            try (Scanner input = new Scanner(System.in)) {
                int pilihan;
                
                do {
                    System.out.println("\n=== Selamat Datang Di Sistem Informasi Manajemen Donor Darah ===");
                    System.out.println("1. Menambah Data Pendonor");
                    System.out.println("2. Menampilkan Data Pendonor");
                    System.out.println("3. Update Data Pendonor");
                    System.out.println("4. Hapus Data Pendonor");
                    System.out.println("5. Keluar");
                    System.out.print("Pilih menu: ");
                    pilihan = input.nextInt();
                    input.nextLine();
                    
                    switch (pilihan) {
                        case 1 -> {
                            System.out.print("Masukkan Nama Anda: ");
                            String nama = input.nextLine();
                            System.out.print("Masukkan Umur Anda: ");
                            int umur = input.nextInt();
                            input.nextLine();
                            System.out.print("Masukkan Golongan Darah Anda: ");
                            String gol = input.nextLine();
                            
                            daftarDonor.add(new Donor(nama, umur, gol));
                            System.out.println("Yey, data berhasil ditambahkan!");
                        }
                        
                        case 2 -> {
                            System.out.println("\n=== Daftar Data Pendonor ===");
                            if (daftarDonor.isEmpty()) {
                                System.out.println("Ups, belum ada data pendonor nih.");
                            } else {
                                for (int i = 0; i < daftarDonor.size(); i++) {
                                    Donor d = daftarDonor.get(i);
                                    System.out.println((i + 1) + ". Nama: " + d.nama +
                                            " | Umur: " + d.umur +
                                            " | Golongan Darah: " + d.golDarah);
                                }
                            }
                        }
                        
                        case 3 -> {
                            System.out.println("\n=== Update Data Pendonor ===");
                            if (daftarDonor.isEmpty()) {
                                System.out.println("Ups, belum ada data pendonor nih.");
                            } else {
                                for (int i = 0; i < daftarDonor.size(); i++) {
                                    Donor d = daftarDonor.get(i);
                                    System.out.println((i + 1) + ". " + d.nama);
                                }
                                System.out.print("Pilih nomor donor yang ingin kamu diupdate: ");
                                int idxUpdate = input.nextInt() - 1;
                                input.nextLine();
                                
                                if (idxUpdate >= 0 && idxUpdate < daftarDonor.size()) {
                                    System.out.print("Masukkan Nama Baru: ");
                                    String namaBaru = input.nextLine();
                                    System.out.print("Masukkan Umur Baru: ");
                                    int umurBaru = input.nextInt();
                                    input.nextLine();
                                    System.out.print("Masukkan Golongan Darah Baru: ");
                                    String golBaru = input.nextLine();
                                    
                                    daftarDonor.set(idxUpdate, new Donor(namaBaru, umurBaru, golBaru));
                                    System.out.println("Yey, data berhasil diupdate!");
                                } else {
                                    System.out.println("Ups, nomor tidak valid!");
                                }
                            }
                        }
                        
                        case 4 -> {
                            System.out.println("\n=== Hapus Data Donor ===");
                            if (daftarDonor.isEmpty()) {
                                System.out.println("Ups, belum ada data pendonor nih.");
                            } else {
                                for (int i = 0; i < daftarDonor.size(); i++) {
                                    Donor d = daftarDonor.get(i);
                                    System.out.println((i + 1) + ". " + d.nama);
                                }
                                System.out.print("Pilih nomor donor yang ingin kamu dihapus: ");
                                int idxHapus = input.nextInt() - 1;
                                input.nextLine();
                                
                                if (idxHapus >= 0 && idxHapus < daftarDonor.size()) {
                                    daftarDonor.remove(idxHapus);
                                    System.out.println("Data berhasil dihapus!");
                                } else {
                                    System.out.println("Ups, nomor tidak valid!");
                                }
                            }
                        }
                        
                        case 5 -> System.out.println("Terima kasih telah menggunakan program ini! See u next time>3");
                        
                        default -> System.out.println("Ups, pilihan tidak valid, silakan coba lagi ya.");
                    }
                    
            } while (pilihan != 5);
        }
    }
    }
