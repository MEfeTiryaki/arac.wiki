# C++ class yanlışları

hpp betiğinizde bulunan bir değişkenin cpp dosyasında gözükmüyorsa 
```
 error: ‘xxx_’ was not declared in this scope
    xxx_;
```
gibi bir hata alıyorsanız. İşlevin başında tür adını eklemeyi unutmuş olabilirsiniz.
```c++
int **TÜRADI**::işlev(){
  return 0_;
}
```
