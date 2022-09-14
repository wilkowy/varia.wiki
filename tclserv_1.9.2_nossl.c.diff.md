# tclserv.c

_This is a modification for Eggdrop 1.9.2 only._

Changes:
* fixes compilation error if OpenSSL is not found

```
@@ -533,0 +534 @@
+#ifdef TLS
@@ -534,0 +536,3 @@
+#else
+      snprintf(s, sizeof s, "%s%d", "", z->port);
+#endif
```