from building import *
import rtconfig

cwd = GetCurrentDir()

src = ['./CMSIS/Device/MM32/MM32F3277/Source/Templates/system_mm32f3277g.c']

CPPPATH = [
    cwd + '/CMSIS/Include',
    cwd + '/CMSIS/Device/MM32/MM32F3277/Include',
]

if rtconfig.PLATFORM in ['gcc']:
    src += ['./CMSIS/Device/MM32/MM32F3277/Source/Templates/gcc/startup_mm32f3270.s']
elif rtconfig.PLATFORM in ['armcc', 'armclang']:
    src += ['./CMSIS/Device/MM32/MM32F3277/Source/Templates/arm/startup_mm32f3270.s']
elif rtconfig.PLATFORM in ['iccarm']:
    src += ['./CMSIS/Device/MM32/MM32F3277/Source/Templates/iar/startup_mm32f3270.s']

group = DefineGroup('CMSIS', src, depend = ['PKG_USING_MM32F3270X_CMSIS'], CPPPATH = CPPPATH)

Return('group')
