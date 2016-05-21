Bundling burp free jar example.

Goal is to see if I can call `burp.StartBurp.main` within an OSGi bundle activator. This works but ultimately fails, probably because Burp calls `System.exit` or something similar. There isn't any useful information displayed either, making it really hard to troubleshoot.

So, this is a dead end, but the exercise of bundling burp itself was good.