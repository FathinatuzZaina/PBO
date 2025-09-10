# PBO Post Test 1
# Fathinatuz Zaina (2409116016)
## Deskripsi
Program ini dibuat guna untuk mengelola data pendonor darah.
Dengan program ini, pengguna dapat melakukan operasi dasar CRUD (Create, Read, Update, Delete) pada data pendonor darah.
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
