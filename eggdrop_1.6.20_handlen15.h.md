# eggdrop_1.6.20_handlen15.h

_This is a modification for Eggdrop 1.6.20 only._

Changes:
* extends handle length to 15 characters (equals NICKLEN on IRCnet)

```
@@ -52 +52,2 @@
-#define HANDLEN 9   /* valid values 9->NICKMAX  */
+//#define HANDLEN 9   /* valid values 9->NICKMAX  */
+#define HANDLEN 15  /* valid values 9->NICKMAX  */
```