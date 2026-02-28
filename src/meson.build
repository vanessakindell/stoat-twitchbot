pkgdatadir = get_option('prefix') / get_option('datadir') / meson.project_name()
moduledir = pkgdatadir / 'stoat_twitchbot'

python = import('python')

conf = configuration_data()
conf.set('PYTHON', python.find_installation('python3').full_path())
conf.set('pkgdatadir', pkgdatadir)
configure_file(
            input: 'stoat-twitchbot.in',
           output: 'stoat-twitchbot',
    configuration: conf,
          install: true,
      install_dir: get_option('bindir'),
     install_mode: 'rwxr-xr-x'
)

stoat_twitchbot_sources = [
    '__init__.py',
    'main.py'
]

install_data(stoat_twitchbot_sources, install_dir: moduledir)
