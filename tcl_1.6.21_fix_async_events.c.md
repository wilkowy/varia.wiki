# tcl_1.6.21_fix_async_events.c

_This is a modification for Eggdrop 1.6.21 only._

Changes:
* fixes issue with asynchronous timers and race conditions

```
@@ -614 +614,2 @@
-  do_tcl_async(context, script, bgtclcallback);
+  //do_tcl_async(context, script, bgtclcallback);
+  do_tcl_sync(context, script, bgtclcallback, 0);
```