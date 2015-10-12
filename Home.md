#include <iostream>
#include <fstream>
using namespace std;
#include <math.h>
void DoiRaHe2( bool a[], int n ,int x)
{

	for ( int i=0; i< n ; i++)
	{
		a[i] = (x >> (n-1 -i)) & 1;// dich sang phải 1 bit bằng phép and
	};
	
}
void GhiMang(ofstream &file, bool a[], int n)
{

	for( int i=0; i< n; i++)
	{
		file<<a[i];// truyen gia cua bien vao file
	}
	file <<"\n";
}
void GhiMaxMin( ofstream &file , int n)
{
	file << n<<"\n";
}
void KhoangTrang(  ofstream &file)
{
	file <<endl;
}
int main()
{
	int n=32;
	static bool *a = new bool [n];
	ofstream file;// ghi file
	file.open( "1461623.txt");
	
	// thap phan voi kieu char
	int i= sizeof( char);
	int k= i * 8;// kich thuoc cua char ... doi ra bit
	int min1=(int) -pow( 2,k*1.0-1);
	GhiMaxMin(file, min1);
	int max1 =(int) pow( 2, k* 1.0 -1)-1;
	GhiMaxMin( file , max1);

	KhoangTrang(file);

	//thap phan voi kieu short
	 i= sizeof( short);
	 k= i * 8;//
	 int min2=(int) -pow( 2,k*1.0-1);
	GhiMaxMin(file, min2);
	 int max2 =(int) pow( 2, k* 1.0 -1)-1;
	GhiMaxMin( file , max2);

	KhoangTrang(file);

	// thap phan voi kieu int
	 i= sizeof( int);
	 k= i * 8;// 
	 int min3=(int) -pow( 2,k*1.0-1);
	GhiMaxMin(file, min3);
	 int max3 =(int) pow( 2, k* 1.0 -1)-1;
	GhiMaxMin( file , max3);

	KhoangTrang(file);
	KhoangTrang(file);

	// nhi phan vs kieu char
	DoiRaHe2( a,8, min1);
	GhiMang(file ,a , 8);
	DoiRaHe2( a, 8,  max1);
	GhiMang(file, a, 8);

	KhoangTrang(file);

	// nhi phan vs kieu short
	DoiRaHe2( a,16, min2);
	GhiMang(file ,a , 16);
	DoiRaHe2( a, 16,  max2);
	GhiMang(file, a, 16);

	KhoangTrang(file);

	// nhi phan vs kieu int
	DoiRaHe2( a,32, min3);
	GhiMang(file ,a , 32);
	DoiRaHe2( a, 32,  max3);
	GhiMang(file, a, 32);

	KhoangTrang(file);

	delete [32] a;
	file.close();

	system("pause");
	return 0;
}
