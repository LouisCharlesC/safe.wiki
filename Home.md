Welcome to the safe wiki!

Welcome improvements:
1. Re-write so that a shared_mutex can be used -> ConstLock and ConstGuard should call *_shared functions. Ideally without using shared_lock, which is c++14, but anyways shared_lock_guard does not exist so we have to code our own.
