For system setup and management, S3K provides the _monitor slice_
capability. This capability grants a process the right execute various critical
functions, including suspending/resuming another process, granting and taking
capabilities, donating execution time, and setting the registers of another
process.

Additionally, from a monitor slice, we can derive new monitor slices. This
allows us to delegate process monitoring rights to other processes. This
capability can be leveraged to facilitate the creation of one process monitor
for per subsystems or establish a hierarchy of process monitors.
