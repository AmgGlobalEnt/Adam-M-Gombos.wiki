Welcome to the Adam-M-Gombos wiki!
From 9c13f48ae73c2440e7ce6c2f4f2b3163bfe8835d Mon Sep 17 00:00:00 2001
From: joernchen <joernchen@phenoelit.de>
Date: Tue, 26 Sep 2017 10:11:35 +0200
Subject: [PATCH] Add information for security relevant issues

Signed-off-by: joernchen <joernchen@phenoelit.de>
---
 app/views/community/index.html.erb | 7 +++++++
 1 file changed, 7 insertions(+)

diff --git a/app/views/community/index.html.erb b/app/views/community/index.html.erb
index 1ab44ae6..4c65d64b 100644
--- a/app/views/community/index.html.erb
+++ b/app/views/community/index.html.erb
@@ -57,6 +57,13 @@
       guide</a> helpful for producing useful bug reports.
   </p>
 
+  <h2> Reporting Security Issues </h2>
+
+  <p>
+    Issues which are security relevant should be disclosed privately to
+    the <a href="mailto:git-security@googlegroups.com">Git Security</a> mailing list.
+  </p>
+
   <h2> IRC Channel </h2>
 
   <p>