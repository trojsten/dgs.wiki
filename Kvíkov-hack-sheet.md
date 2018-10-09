## Keď treba polinkovať obrázky k slovenským

    cd <volume>/languages/slovak/
    find . -name "*.svg" -exec ln -s -T ../../slovak/{} ../<language>/{} \;