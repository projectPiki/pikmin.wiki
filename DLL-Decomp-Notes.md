Local functions (i.e. static, e.g. `_Print` and `_Error`) are emitted by MSVC after the first function to use it.  If no function uses it, I think it will never be emitted.

Weak functions (i.e. inline) seem to appear in the order they were declared; I assume after global functions are emitted (in what TU?).  This order also usually resembles the order of symbols scraped from the ILK (but not always?).

Global functions (i.e. non-static) appear in the same order as in the GCN build with no interruptions (save for emitted static functions / that thing where MetroWerks reverses the order of function definitions in a TU, I forget the setting).  This is very useful for locating UNUSED functions identified by the MetroWerks linker map.