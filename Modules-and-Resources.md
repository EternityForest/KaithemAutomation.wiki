# Modules and Resources

Kaithem has the concept of "modules" which are different from Python modules. They are containers for files, pages, automation code,
and anything else some plugin defines as a resource type.

## Name rules

No resource may have a . in the filename, to avoid confusion with the . used in the file extensions on-disk. Formerly they could contain a
slash, but now this is purely reserved for the directory separator.