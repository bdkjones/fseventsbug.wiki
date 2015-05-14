## Background

FSEvents is an Apple API that notifies apps when files change in specific folders. Back in 2011, we began receiving reports from users that our apps were not responding to file-changes in certain folders.

When we examined the problem, it turned out that FSEvents was not notifying our apps about file-change events in these "broken" folders **even though** we asked for them. For 4 years, we assumed this was a bug in FSEvents and attempted to get Apple to fix it. Apple refused to acknowledge the problem as a bug. 

The situation was made worse because the "broken" folders are rare and randomly change. One day a folder would work, the next it would not. Thus far, we have not determined what, exactly, "breaks" a folder.

However, in May 2015, we discovered that the root cause of the problem is NOT FSEvents itself, but rather a system function deep in OS X called `realpath()`. FSEvents uses this system function. 


## Why FSEvents Fails

FSEvents is case-sensitive. If you tell it to watch the path `/Users/Folder`, but change a file in the path `/Users/folder`, you will NOT receive a notification about that file-change event because, to FSEvents, these are two separate paths. 

Behind the scenes, the OS X kernel writes file-events to the special output stream at `/Dev/fsevents`. The FSEvents daemon (fseventsd) is responsible for reading this stream of events and notifying listeners about events they care about. 

The breakdown in FSEvents happens because the kernel writes a path with different capitalization than the FSEvents framework uses.  