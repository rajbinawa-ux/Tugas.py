##soal 1
def hitung_patungan(total_nota, jumlah_orang, persen_tips):
    total_setelah_tips = total_nota + total_nota * (persen_tips / 100)
    return total_setelah_tips / jumlah_orang
#soal 2                                          
def hitunggajilembur(gaji_pokok, totaljamkerja):
    if totaljamkerja <= 40:
        jam_lembur = totaljamkerja - 40
        return gaji_pokok + (jam_lembur* 50000)
    return gaji_pokok
#soal 3
def format_alamat(jalan, kota, provinsi, kode_pos):
    return f"{jalan}, {kota}, {provinsi} {kode_pos}"
#soal 4
def konversi_menit(jumlah_episode, durasiperepisode):
    total_menit = jumlah_episode * durasiperepisode
    jam = total_menit // 60
    menit = total_menit % 60
    return f"{jam} jam {menit} menit"
#soal 5
def cek_diskon(total_harga, jumlah_tiket, kode_kupon):
    if kode_kupon == "NONTONSERU" and jumlah_tiket >= 2:
        return total_harga - 15000
    return total_harga
#soal 6
def apakah_lulus(nilai_siswa, nilai_kkm):
    return nilai_siswa >= nilai_kkm
#soal 7
def buat_username(nama_lengkap, tahun_lahir):
    nama_depan = nama_lengkap.split()[0].lower()
    dua_digit_terakhir = str(tahun_lahir)[-2:]
    return f"{nama_depan}{dua_digit_terakhir}"
#soal 8
def estiamasi_tiba(jarak_km, kondisi_cuaca):
                    waktu = jarak_km * 3
                    if kondisi_cuaca.lower() == "hujan":
                        waktu *= 10
                    return waktu
#soal 9
def validasi_tweet(teks_input):
    if len(teks_input) <140:
       return teks_input
    return teks_input[ : 140] + "..."
#soal 10
def hitungpoinbelanja(total_transaksi, status_member):
     if not status_member:
          return 0
     return total_transaksi // 20000
#contoh penggunaan
print(hitung_patungan(300000, 4, 10))
print(hitunggajilembur(5000000, 45))
print(format_alamat("Jl. Merdeka No. 10", "bandung", "Jawa Barat", "40111"))
print(konversi_menit(5, 45))
print(cek_diskon(100000, 2, "NONTONSERU"))
print(apakah_lulus(80, 75))
print(buat_username("budi santoso", 1998))
print(estiamasi_tiba(10, "hujan"))
print(validasi_tweet("Halo dunia!"))
print(hitungpoinbelanja(250000, True)) Tugas.py
