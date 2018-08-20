## Keď treba polinkovať obrázky k slovenským

    cd 00/languages/slovak/
    find . -name "*.svg" -exec ln -s -T ../../slovak/{} ../hungarian/{} \;