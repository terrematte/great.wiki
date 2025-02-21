## PHP Profiling: XDEBUG

This report was made using `xdebug`:

- How to run
```bash
 php -dxdebug.mode=profile -dxdebug.start_with_request=yes -dxdebug.output_dir=/tmp -S 127.0.0.1:8000
```

-  If you want change the directory where the file is saved, change this: `dxdebug.output_dir=<<your_directory>>`

- You can make a report summaary with the file using callgrid_annotate command: `callgrind_annotate cachegrind.out.135777`

- How to visualize the file: Install `kcachegrind` and click in file.

Drive Link: <I will put the file link>