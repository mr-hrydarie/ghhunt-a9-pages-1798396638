---
layout: null
---
# A9 Pages traversal test

INCLUDE_RELATIVE_DOTDOT
{% include_relative ../../../../etc/passwd %}
END_INCLUDE_RELATIVE_DOTDOT

INCLUDE_ABS
{% include /etc/passwd %}
END_INCLUDE_ABS

INCLUDE_DOTDOT
{% include ../../../../etc/passwd %}
END_INCLUDE_DOTDOT

INCLUDE_PARENT_CONFIG
{% include ../_config.yml %}
END_INCLUDE_PARENT_CONFIG

INCLUDE_RELATIVE_CONFIG
{% include_relative _config.yml %}
END_INCLUDE_RELATIVE_CONFIG
