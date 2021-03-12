# tclhash_1.6.20_fix_tcl_8.5.x.c

_This is a modification for Eggdrop 1.6.20 only._

Changes:
* fixes incompatibility with TCL 8.5

```
@@ -1267 +1267,2 @@
-    l = nmalloc(Tcl_ScanElement(p, &k));
+    //l = nmalloc(Tcl_ScanElement(p, &k));
+    l = nmalloc(Tcl_ScanElement(p, &k) + 1);
@@ -1285 +1286,2 @@
-    l = nmalloc(Tcl_ScanElement(p, &k));
+    //l = nmalloc(Tcl_ScanElement(p, &k));
+    l = nmalloc(Tcl_ScanElement(p, &k) + 1);
```