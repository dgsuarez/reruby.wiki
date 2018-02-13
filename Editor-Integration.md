There are 2 basic options you'll probably want to use when making an editor
integration for Reruby:

* file position arguments
* JSON reports

### File position arguments

Instead of using ruby-style `Namespace::Paths`, it's easier from an editor to
use regular file system paths. Reruby needs both the file and a  position
inside it, you must use one of the following formats:

* Full range: `file_path:start_line:start_column:end_line:end_column`
* Line range: `file_path:line`

Full ranges are required for some commands such as `extract_method`, for others
like `rename_const` any line inside the Namespace to rename is enough.

In order to use this, you need to specify the `-l / --location` flag


### JSON reports

Reruby can output a JSON report with the file operations it has taken, this is
useful to refresh, close or rename buffers in the editor. An example JSON
report for a `rename_const` operation:

```{.json}
{
  "changed": [
    "lib/reruby/instances_to_readers.rb",
    "lib/reruby/rename_const.rb",
    "lib/reruby/extract_method.rb",
    "lib/reruby/actions/bulk_file_operations.rb",
    "lib/reruby/explode_namespace.rb",
    "spec/spec_helper.rb",
    "lib/reruby.rb"
  ],
  "renamed": [
    ["lib/reruby/changed_files.rb", "lib/reruby/file_changes.rb"],
    ["spec/reruby/changed_files_spec.rb", "spec/reruby/file_changes_spec.rb"]
  ],
  "created": [

  ],
  "removed": [

  ]
}
```

* `changed`, `removed` and `deleted` are file lists.
* `renamed` is a list of `[old_file_path, new_file_path]` pairs

You can enable JSON reports with `--report json`. Reports are outputted in
`STDOUT`, all other messages that Reruby may output go in `STDERR`.

### Full example

If on a regular CLI session you would write

`reruby rename_const Some::Const NewConst`

When integrating this can become:

`reruby rename_const --report json -l some/const.rb:2 NewConst`

Or, for a command that requires a full range:

`reruby extract_method --report json -l some/const.rb:2:1:5:19 new_method_name`

