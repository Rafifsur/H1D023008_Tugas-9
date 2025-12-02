# Tugas  9 - Pertemuan 11
Rafif Surya Murtadha<br>
H1D023008 <br>
Shift C <br>

# Toko Kita 
Aplikasi Flutter untuk manajemen produk dengan fitur CRUD (Create, Read, Update, Delete).

## Deskripsi
Aplikasi ini adalah sistem manajemen produk sederhana yang memungkinkan pengguna untuk:
- Login dan Register
- Melihat daftar produk
- Menambah produk baru
- Mengubah data produk
- Menghapus produk

## Proses Register
 a. Screenshoot form dan isi form <br>
 ![alt text](image.png) /><br>
 ini adalah tampilan form register
   - Input form (Gagal register) <br>
   ![alt text](image-1.png)><br>
     akan muncul alert jika salah satu form salah untuk pengisiannya
  - Input form (Berhasil register)<br>
    ![alt text](image-2.png)<br>
    Jika berhasil akan mengeluarkan dialog success register dan klik ok, akan diarahkan ke halaman login
     
## Proses Login
 a. Screenshoot form dan isi form <br>
 ![alt text](image-3.png)<br>
 ini adalah tampilan form login.
   - Input form (Gagal Login)<br>
    ![alt text](image-4.png)<br>
     Jika saat input email dan password tidak sesuai dengan yang di daftarkan maka akan muncul dialog gagal login.
   - Input Form (Berhasil Login)<br>
     Jika Login berhasil akan langsung diarahkan ke halaman list produk (produk_page)

## Proses Create Produk
```
simpan() {
    setState(() {
      _isLoading = true;
    });
    Produk createProduk = Produk(id: null);
    createProduk.kodeProduk = _kodeProdukTextboxController.text;
    createProduk.namaProduk = _namaProdukTextboxController.text;
    createProduk.hargaProduk = int.parse(_hargaProdukTextboxController.text);
    ProdukBloc.addProduk(produk: createProduk).then(
      (value) {
        Navigator.of(context).push(
          MaterialPageRoute(
            builder: (BuildContext context) => const ProdukPage(),
          ),
        );
      },
      onError: (error) {
        showDialog(
          context: context,
          builder: (BuildContext context) => const WarningDialog(
            description: "Simpan gagal, silahkan coba lagi",
          ),
        );
      },
    );
    setState(() {
      _isLoading = false;
    });
  }
```
Untuk fungsi create ada pada function simpan diatas jadi ketika button simpan diklik akan membuat sebuah produk baru yang akan masuk ke dalam database
- Screenshoot<br>
  ![alt text](image-6.png)
![alt text](image-7.png)
![alt text](image-8.png)


## Proses Edit
```
ubah() {
    setState(() {
      _isLoading = true;
    });
    Produk updateProduk = Produk(id: widget.produk!.id!);
    updateProduk.kodeProduk = _kodeProdukTextboxController.text;
    updateProduk.namaProduk = _namaProdukTextboxController.text;
    updateProduk.hargaProduk = int.parse(_hargaProdukTextboxController.text);
    ProdukBloc.updateProduk(produk: updateProduk).then(
      (value) {
        Navigator.of(context).push(
          MaterialPageRoute(
            builder: (BuildContext context) => const ProdukPage(),
          ),
        );
      },
      onError: (error) {
        showDialog(
          context: context,
          builder: (BuildContext context) => const WarningDialog(
            description: "Permintaan ubah data gagal, silahkan coba lagi",
          ),
        );
      },
    );
    setState(() {
      _isLoading = false;
    });
  }
```
Untuk fungsi edit data ada pada function ubah diatas, jadi ketika dihalaman list produk salah satu produk diklik akan menampilkan form dengan isi yang sama dengan produk yang kita pilih dan bisa mengedit data misal nama atau harganya dan klik ubah, itu akan mengubah data suatu produk yang nantiknya di list produknya juga ikut keubah
- Screenshoot<br>
 ![alt text](image-9.png)
  ketika salah satu produk diklik akan memunculkan halaman detail produk yang ada fitur untuk edit dan delete
  ![alt text](image-10.png)
  ![alt text](image-11.png)

## Proses Delete
```
void confirmHapus() {
    AlertDialog alertDialog = AlertDialog(
      content: const Text("Yakin ingin menghapus data ini?"),
      actions: [
        //tombol hapus
        OutlinedButton(
          child: const Text("Ya"),
          onPressed: () {
            ProdukBloc.deleteProduk(id: int.parse(widget.produk!.id!)).then(
              (value) => {
                Navigator.of(context).push(
                  MaterialPageRoute(builder: (context) => const ProdukPage()),
                ),
              },
              onError: (error) {
                showDialog(
                  context: context,
                  builder: (BuildContext context) => const WarningDialog(
                    description: "Hapus gagal, silahkan coba lagi",
                  ),
                );
              },
            );
          },
        ),
        //tombol batal
        OutlinedButton(
          child: const Text("Batal"),
          onPressed: () => Navigator.pop(context),
        ),
      ],
    );
    showDialog(builder: (context) => alertDialog, context: context);
  }
```
Ketika klik delete akan ada confirm ketika klik ya akan mengarah ke halaman list produk dengan produk yang dihapus itu akan hilang
- Screenshoot <br>
  ![alt text](image-12.png)
![alt text](image-13.png)

## Proses Logout
klik sidebar ,Ketika logout diklik maka akan keluar dari halaman list produk dan kembali ke halaman login <br>
![alt text](image-14.png)

# Sekian Terima Kasih

  
  

  
  





