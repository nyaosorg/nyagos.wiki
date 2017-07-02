```lua
-- vim:set ft=lua:

-- Merge default .nyagos on nyagos source folder for color prompt
local default_nyagos = os.getenv("USERPROFILE").."\\GoSrc\\nyagos\\src\\.nyagos"
local fd,_ = io.open(default_nyagos)
if fd then
    fd:close()
    local chank,err = loadfile(default_nyagos)
    if err then
        print(err)
    elseif chank then
        chank()
    else
        print(default_nyagos..": fail to run")
    end
end

-- Add %PATH%
addpath "%USERPROFILE%\\Local\\bin"
addpath "%USERPROFILE%\\Share\\bin"
addpath "%USERPROFILE%\\Local\\Program Files\\go\\bin"

-- Set other environment variable
set{
    GOROOT=("%USERPROFILE%\\Local\\Program Files\\go"),
    GOPATH=("%USERPROFILE%\\GoSrc;%USERPROFILE%\\Local\\Src"),
    TZ='JST-9',
    HGMERGE="gvim.exe -d",
    HGPAGER="more.com",
    EDITOR="gvim.exe",
    PAGER="nkf32.exe -w8 | cure",
    GIT_PAGER="nkf32.exe -w8 | cure",
    TERM="msys"
}

alias{
    -- If make.cmd exists, 'make' run make.cmd . Otherwise it run nmake.exe
    make = function(args)
        local joined = table.concat(args,' ')
        if nyagos.access(".\\make.cmd",0) then
            x('.\\make.cmd '..joined)
        else
            x('nmake '..joined)
        end
    end,
    unitar="minitar --convert-charset=utf8",
}

if nyagos.getenv("PROCESSOR_ARCHITEW6432") == "AMD64" then
    --- Only 64 bit PC
    addpath "%USERPROFILE%\\Local\\bin64"
    addpath "%USERPROFILE%\\Share\\bin64"
    addpath "%USERPROFILE%\\Share\\Program Files\\vim74-kaoriya-win64"
    x'source "C:\\Program Files (x86)\\Microsoft Visual Studio 10.0\\VC\\vcvarsall.bat" x86'
else
    --- Only 32 bit PC
    addpath "%USERPROFILE%\\Share\\Program Files\\vim74-kaoriya-win32"
    x'source "C:\\Program Files\\Microsoft Visual Studio 10.0\\VC\\vcvarsall.bat" x86'

end

--- On some PC, vim 7 can not run, so use vim 3
if nyagos.getenv("COMPUTERNAME") == "SUMIDEN" then
    set{ EDITOR="jvim.exe -k T" }
end

print ".nyagos done"
```