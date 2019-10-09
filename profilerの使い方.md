Makefileを下記のように修正する(Link時のオプションを変更する)
```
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
Each sample counts as 0.01 seconds.
  %   cumulative   self              self     total           
 time   seconds   seconds    calls  Ts/call  Ts/call  name    
 44.47      0.04     0.04                             std::_Hashtable<std::string, std::pair<std::string const, std::shared_ptr<tree::Item> >, std::allocator<std::pair<std::string const, std::shared_ptr<tree::Item> > >, std::__detail::_Select1st, std::equal_to<std::string>, std::hash<std::string>, std::__detail::_Mod_range_hashing, std::__detail::_Default_ranged_hash, std::__detail::_Prime_rehash_policy, std::__detail::_Hashtable_traits<true, false, true> >::_M_find_before_node(unsigned long, std::string const&, unsigned long) const
 11.12      0.05     0.01                             tree::create_tree(std::shared_ptr<tree::Item>&, std::istream&, char)
 11.12      0.06     0.01                             tree::LineItemVisitor::visit(tree::Item&)
 11.12      0.07     0.01                             tree::split(std::vector<std::string, std::allocator<std::string> >&, std::string const&, char)
 11.12      0.08     0.01                             std::_List_base<std::weak_ptr<tree::Item>, std::allocator<std::weak_ptr<tree::Item> > >::_M_clear()
 11.12      0.09     0.01                             std::__detail::_Map_base<std::string, std::pair<std::string const, std::shared_ptr<tree::Item> >, std::allocator<std::pair<std::s
```
