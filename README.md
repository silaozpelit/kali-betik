# kali-betik                                                                                 
┌──(kali㉿kali1337)-[~]
└─$ cat operator.sh
echo "A değerini gir"
read A

echo "B değerini gir"
read B

echo "Operator giriniz"
read C

if [ "$C" = "AND" ]; then
    if [ $A -eq 1 ] && [ $B -eq 1 ]; then
        echo "Sonuç: 1"
    else
        echo "Sonuç: 0"
    fi

elif [ "$C" = "OR" ]; then
    if [ $A -eq 1 ] || [ $B -eq 1 ]; then
        echo "Sonuç: 1"
    else
        echo "Sonuç: 0"
    fi

elif [ "$C" = "NOT" ]; then
    if [ $A -eq 1 ]; then
        echo "Sonuç: 0"
    else
        echo "Sonuç: 1"
    fi

else
    echo "Geçersiz operator! AND, OR veya NOT giriniz."
fi

┌──(kali㉿kali1337)-[~]
└─$ chmod +x operator.sh
./operator.sh

A değerini gir
1
B değerini gir
0
Operator giriniz
AND
Sonuç: 0
