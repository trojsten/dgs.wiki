## Create image symlinks to `slovak` version
    cd <volume>/languages/slovak/
    find . -name "*.svg" -exec ln -s -T ../../slovak/{} ../<language>/{} \;