
# Interesting extract from readelf -d hello: 

The lib appears with NEEDED type.
The RPATH indicates the path to use to access the lib.

  Étiquettes Type                         Nom/Valeur
 0x0000000000000001 (NEEDED)             Bibliothèque partagée : [libmessage.so]
 0x0000000000000001 (NEEDED)             Bibliothèque partagée : [libc.so.6]
 0x000000000000000f (RPATH)              Bibliothèque rpath : [$ORIGIN]

# Interesting extract from readelf -s hello: 

print_message function is undefined

   Num:    Valeur         Tail Type    Lien   Vis      Ndx Nom

     6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message

# Interesting extract from readelf -d libmessage.so: 

The lib appears with SONAME type.

  Étiquettes Type                         Nom/Valeur
 0x000000000000000e (SONAME)             Bibliothèque soname : [libmessage.so]

# Interesting extract from readelf -s libmessage.so: 

print_message function is defined.

   Num:    Valeur         Tail Type    Lien   Vis      Ndx Nom
     8: 00000000000005e0    12 FUNC    GLOBAL DEFAULT   11 print_message
