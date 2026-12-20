# C++ Protected Ne İşe Yarar
## Nerede karşılaştım?
Programlamaya giriş dersi dönem projesi yaparken
## Ne öğrendim?
protected ile verileri ve fonksiyonları sadece o sınıfa, o sınıftan türetilen sınıflara ve arkadaşlarına(friend) açarız. Private ise türetilen sınıflardan
erişilemeyecek veriler ve fonksiyonlarda kullanılır.
## Örnek
```
#include <iostream>
#include <string>
using namespace std;

class Kisi{
	protected:
		string tc;
		string ad;
		string soyad;
		string telefon;
		string email;
	public:
		Kisi(string t, string a, string s, string tel, string e){
			tc=t;
			ad=a;
			soyad=s;
			telefon=tel;
			email=e;
		}
};
class Personel: public Kisi {  //personel de kişi sınıfında bir üye
	private:
		string personelNo;
		string birim;
		string gorev;
		string iseBaslamaTarihi;
	public:
		Personel(string t, string a, string s, string tel, string e, string p, string b, string g, string i)
		: Kisi(t, a, s, tel, e){
			personelNo=p;
			birim=b;
			gorev=g;
			iseBaslamaTarihi=i;
		}
};
```
## Kaynak
[Ders 72 C++ Programlamada Nesne Yönelimli Programlama ve Mantığı](https://www.youtube.com/watch?v=S0g4tVU-YYE&t=5s)
