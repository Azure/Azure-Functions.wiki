# Known Issues and Limitations

~~* Only 1 and 0 pre-warmed instances will work consistently for your app.  If you set pre-warmed instance count to greater than 1 it may not always be honored.  The fix is scheduled to roll out in May.~~ (fixed)
* You can only set the maximum burst count to <= 20.  This is scheduled to increase later in the preview.
* The Premium plan preview currently supports functions running in .NET, Node, or Java through Windows infrastructure.
  ~~* Python running on the Linux infrastructure is not yet supported ~~ (supported now)
* Your scaled out instance may be recycled after 12 minutes of the last trigger, meaning that functions running longer than 12 minutes may be terminated.