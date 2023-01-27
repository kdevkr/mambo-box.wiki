```q
.f.filesize:{("B";"KB";"MB";"GB";"TB")[i]{y,x}'.Q.f[2] each x%l i:(l:-1 1024,`long$1024 xexp 2 3 4) bin x}
.log.w:{x:.z.p;w:.Q.w[];fw:.f.filesize w;-1("T"sv string("d"$x;"t"$x))," [Memory] Used:",(fw`used),", Heap:",(fw`heap),", Peak:",(fw`peak),", Active sockets:",(string count .z.H);w}
```