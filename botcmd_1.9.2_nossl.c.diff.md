# botcmd.c

_This is a modification for Eggdrop 1.9.2 only._

Changes:
* fixes compilation error if OpenSSL is not found

```
@@ -725,0 +726 @@
+#ifdef TLS
@@ -726,0 +728,3 @@
+#else
+  addbot(newbot, dcc[idx].nick, next, x, i, 0);
+#endif
```