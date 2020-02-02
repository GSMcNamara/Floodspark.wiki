Contributions are welcome. 

This list of good-to-know items will grow:
* Resty's NGINX config has lua_code_cache set to "on". Either set it to "off" in both locations or restart NGINX every time you modify the Lua code to see your changes take effect. [More info](https://github.com/openresty/lua-nginx-module/blob/master/README.markdown#lua_code_cache)