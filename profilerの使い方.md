Makefileを下記のように修正する(-pgを追加する)
```
CFLAGS = -Wall -I. --std=c++11 -c -O2 -pg
LDFLAGS =-pg
```
プログラムを実行する
```
./treeview  -l <a >/dev/null
```
結果を確認する
```
gprof treeview [gmon.out: 省略可能]
```
結果
```
index % time    self  children    called     name
                                                 <spontaneous>
[1]     72.7    0.02    0.06                 tree::create_tree(std::shared_ptr<tree::Item>&, std::istream&, char) [1]
                0.03    0.00  627176/788545      std::_Hashtable<std::string, std::pair<std::string const, std::shared_ptr<tree::Item> >, std::allocator<std::pair<std::string const, std::shared_ptr<tree::Item> > >, std::__detail::_Select1st, std::equal_to<std::string>, std::hash<std::string>, std::__detail::_Mod_range_hashing, std::__detail::_Default_ranged_hash, std::__detail::_Prime_rehash_policy, std::__detail::_Hashtable_traits<true, false, true> >::_M_find_before_node(unsigned long, std::string const&, unsigned long) const [2]
                0.01    0.01  161369/161369      std::__detail::_Map_base<std::string, std::pair<std::string const, std::shared_ptr<tree::Item> >, std::allocator<std::pair<std::string const, std::shared_ptr<tree::Item> > >, std::__detail::_Select1st, std::equal_to<std::string>, std::hash<std::string>, std::__detail::_Mod_range_hashing, std::__detail::_Default_ranged_hash, std::__detail::_Prime_rehash_policy, std::__detail::_Hashtable_traits<true, false, true>, true>::operator[](std::string const&) [6]
                0.01    0.00  133456/133456      tree::split(std::vector<std::string, std::allocator<std::string> >&, std::string const&, char) [7]
                0.00    0.00       1/13          frame_dummy [9]
-----------------------------------------------
                0.01    0.00  161369/788545      std::__detail::_Map_base<std::string, std::pair<std::string const, std::shared_ptr<tree::Item> >, std::allocator<std::pair<std::string const, std::shared_ptr<tree::Item> > >, std::__detail::_Select1st, std::equal_to<std::string>, std::hash<std::string>, std::__detail::_Mod_range_hashing, std::__detail::_Default_ranged_hash, std::__detail::_Prime_rehash_policy, std::__detail::_Hashtable_traits<true, false, true>, true>::operator[](std::string const&) [6]
                0.03    0.00  627176/788545      tree::create_tree(std::shared_ptr<tree::Item>&, std::istream&, char) [1]
[2]     36.4    0.04    0.00  788545         std::_Hashtable<std::string, std::pair<std::string const, std::shared_ptr<tree::Item> >, std::allocator<std::pair<std::string const, std::shared_ptr<tree::Item> > >, std::__detail::_Select1st, std::equal_to<std::string>, std::hash<std::string>, std::__detail::_Mod_range_hashing, std::__detail::_Default_ranged_hash, std::__detail::_Prime_rehash_policy, std::__detail::_Hashtable_traits<true, false, true> >::_M_find_before_node(unsigned long, std::string const&, unsigned long) const [2]
-----------------------------------------------
                0.02    0.00   53791/53791       std::_Sp_counted_ptr<tree::Item*, (__gnu_cxx::_Lock_policy)2>::_M_dispose() [4]
[3]     18.2    0.02    0.00   53791         std::_List_base<std::weak_ptr<tree::Item>, std::allocator<std::weak_ptr<tree::Item> > >::_M_clear() [3]
                0.00    0.00   40739/53791       std::_Sp_counted_ptr<tree::Item*, (__gnu_cxx::_Lock_policy)2>::_M_destroy() [18]
```
