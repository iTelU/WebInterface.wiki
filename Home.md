Welcome to the WebInterface wiki!

#  Halaman untuk website dibagi menjadi 3 bagian
1. Login dan Registrasi
2. Dashboard untuk daftar menu makanan dan minuman
3. Dashboard untuk transaksi

# Perlu diketahui bahwa requirement untuk website kita saat ini adalah sbb:

1. login & registrasi resto
2. dashboard resto -> list menu, kelola menu
3. dashboard transaksi -> list order (status harus ada) , list nota (data pelangggan order)

## 1. Login dan Registrasi
- jenis resto
- nama toko
- nama pemilik
- username
- password
- deskripsi usaha (jam dan hari kerja) 
- alamat
- maps untuk pin pada alamat.

## 2. Dashboard Resto
- Tombol Kelola Menu Makanan dan Minuman
masuk tombol makanan dan minuman, tampil:

	Input list (kiri):
	- Nama Makanan
	- Deskripsi makanan
	- Harga terbaru
	- foto

	Tabel view (kanan):
	- Nama Makanan
	- Deskripsi makanan
	- Harga terbaru
	- foto

## 3. Dashboard Transaksi
masuk tombol transaksi, tampil:
	1. List order
		*  Nama pemesan
		*  Alamat pemesan
		*  ID order
		*  Nama menu yang dipilih
		*  harga satuan
		*  harga total
		*  status (proses verifikasi, dibuat text field)

	   ## tombol update (pada android ada ini, website tidak), proses akan kita sesuaikan kembali dengan bagian android
		### ubah pesanan
		### cancel pesanan

	     
#  Untuk halaman home dan setting ataupun profile isinya akan menyesuiakan dengan fitur yang akan kita kerjakan. branch yang perlu dibuat sementara ini adalah sbb:

> 1. login dan registrasi
> 2. dashboard menu di restoran
> 3. dashboard transaksi
> 4. home dan setting ataupun profile
