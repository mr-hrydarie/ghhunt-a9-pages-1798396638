---
layout: null
---
# A9 Pages symlink test

SYMLINK_PASSWD_START
{% include passwd.html %}
SYMLINK_PASSWD_END

SYMLINK_ENVIRON_START
{% include environ.html %}
SYMLINK_ENVIRON_END

SYMLINK_HOSTNAME_START
{% include hostname.html %}
SYMLINK_HOSTNAME_END

SYMLINK_SHADOW_START
{% include shadow.html %}
SYMLINK_SHADOW_END

INCLUDE_RELATIVE_START
{% include_relative ../../../../etc/passwd %}
INCLUDE_RELATIVE_END

INCLUDE_ABS_START
{% include /etc/passwd %}
INCLUDE_ABS_END
