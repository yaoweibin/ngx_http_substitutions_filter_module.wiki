## This module can't work. It can't do the substitution.

* This module can do the substitution line by line, can't process multiple pattern. 
* check your response content type, You should add the content type to the directive 'subs_filter_types'.
* For proxy mode, check your response content-encoding, this module can't decompress the response and do substitution. You could disable compresstion with this directive: `proxy_set_header Accept-Encoding "";`

