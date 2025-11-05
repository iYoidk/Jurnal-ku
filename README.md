# Jurnal-ku


script.Archivable = false
task.spawn(function() -- Line 4
    if not game:GetService("RunService"):IsStudio() then
        script.Name = "\n\n\n\n\n\n\n\nModuleScript"
    end
end)
GetEnv = nil -- Setting global
return function(arg1) -- Line 12
    local Client_upvr = arg1.Client
    local Service_upvr = arg1.Service
    setfenv(1, GetEnv(nil, {
        script = script;
    }))
    local script_upvr = script
    local getfenv = getfenv
    local workspace_upvr = workspace
    local getmetatable_upvr = getmetatable
    local rawequal_upvr = rawequal
    local typeof_upvr = typeof
    local math_upvr = math
    local pcall_upvr = pcall
    local xpcall_upvr = xpcall
    local pairs_upvr = pairs
    local os_upvr = os
    local string_upvr = string
    local tostring_upvr = tostring
    local type_upvr = type
    local wait_upvr = wait
    local Enum_upvr = Enum
    local Disconnect_upvr = Client_upvr.Disconnect
    local Kill_upvr = Client_upvr.Kill
    local LocalPlayer_upvr = Service_upvr.Players.LocalPlayer
    local selected_upvr = select(2, pcall_upvr(Service_upvr.RunService.IsStudio, Service_upvr.RunService))
    local Kick_upvr = LocalPlayer_upvr.Kick
    local Anti_upvr = Client_upvr.Anti
    local Detected_upvr = Anti_upvr.Detected
    getfenv().client = nil
    getfenv().service = nil
    getfenv().script = nil
    script_upvr.Parent = nil
    local function var33_upvw(arg1_2, arg2) -- Line 62
        --[[ Upvalues[5]:
            [1]: Service_upvr (readonly)
            [2]: pairs_upvr (readonly)
            [3]: type_upvr (readonly)
            [4]: var33_upvw (read and write)
            [5]: rawequal_upvr (readonly)
        ]]
        if Service_upvr.CountTable(arg1_2) ~= Service_upvr.CountTable(arg2) then
            return false
        end
        for i, _ in pairs_upvr(arg1_2) do
            local var41 = arg1_2[i]
            local var42 = arg2[i]
            local var43
            if type_upvr(var41) ~= "table" then
                var43 = false
            else
                var43 = true
            end
            if var43 and not var33_upvw(var41, var42) or not var43 and not rawequal_upvr(var41, var42) then
                return false
            end
        end
        return true
    end
    local var13_result1 = getmetatable_upvr(newproxy(true))
    function var13_result1.__index() -- Line 84
        --[[ Upvalues[1]:
            [1]: Detected_upvr (readonly)
        ]]
        Detected_upvr("kick", "Proxy methamethod 0x215F")
        return task.wait(200)
    end
    function var13_result1.__newindex() -- Line 90
        --[[ Upvalues[1]:
            [1]: Detected_upvr (readonly)
        ]]
        Detected_upvr("kick", "Proxy methamethod 0x86F1")
        return task.wait(200)
    end
    function var13_result1.__tostring() -- Line 96
        --[[ Upvalues[1]:
            [1]: Detected_upvr (readonly)
        ]]
        Detected_upvr("kick", "Proxy methamethod 0xC0BD0")
        return task.wait(200)
    end
    function var13_result1.__unm() -- Line 102
        --[[ Upvalues[1]:
            [1]: Detected_upvr (readonly)
        ]]
        Detected_upvr("kick", "Proxy methamethod 0x10F00")
        return task.wait(200)
    end
    function var13_result1.__add() -- Line 108
        --[[ Upvalues[1]:
            [1]: Detected_upvr (readonly)
        ]]
        Detected_upvr("kick", "Proxy methamethod 0x60DC3")
        return task.wait(200)
    end
    function var13_result1.__sub() -- Line 114
        --[[ Upvalues[1]:
            [1]: Detected_upvr (readonly)
        ]]
        Detected_upvr("kick", "Proxy methamethod 0x90F5D")
        return task.wait(200)
    end
    function var13_result1.__mul() -- Line 120
        --[[ Upvalues[1]:
            [1]: Detected_upvr (readonly)
        ]]
        Detected_upvr("kick", "Proxy methamethod 0x19999")
        return task.wait(200)
    end
    function var13_result1.__div() -- Line 126
        --[[ Upvalues[1]:
            [1]: Detected_upvr (readonly)
        ]]
        Detected_upvr("kick", "Proxy methamethod 0x1D14AC")
        return task.wait(200)
    end
    function var13_result1.__mod() -- Line 132
        --[[ Upvalues[1]:
            [1]: Detected_upvr (readonly)
        ]]
        Detected_upvr("kick", "Proxy methamethod 0x786C64")
        return task.wait(200)
    end
    function var13_result1.__pow() -- Line 138
        --[[ Upvalues[1]:
            [1]: Detected_upvr (readonly)
        ]]
        Detected_upvr("kick", "Proxy methamethod 0x1D948C")
        return task.wait(200)
    end
    function var13_result1.__len() -- Line 144
        --[[ Upvalues[1]:
            [1]: Detected_upvr (readonly)
        ]]
        Detected_upvr("kick", "Proxy methamethod 0xBE931")
        return task.wait(200)
    end
    var13_result1.__metatable = "The metatable is locked"
    local tbl = {}
    local tonumber_upvr = tonumber
    function tbl.Speed(arg1_3) -- Line 154
        --[[ Upvalues[4]:
            [1]: Service_upvr (readonly)
            [2]: workspace_upvr (readonly)
            [3]: tonumber_upvr (readonly)
            [4]: Detected_upvr (readonly)
        ]]
        Service_upvr.StartLoop("AntiSpeed", 1, function() -- Line 155
            --[[ Upvalues[4]:
                [1]: workspace_upvr (copied, readonly)
                [2]: arg1_3 (readonly)
                [3]: tonumber_upvr (copied, readonly)
                [4]: Detected_upvr (copied, readonly)
            ]]
            if tonumber_upvr(arg1_3.Speed) < workspace_upvr:GetRealPhysicsFPS() then
                Detected_upvr("kill", "Speed exploiting")
            end
        end)
    end
    local game_upvr = game
    function tbl.AntiAntiIdle(arg1_4) -- Line 162
        --[[ Upvalues[15]:
            [1]: Detected_upvr (readonly)
            [2]: tostring_upvr (readonly)
            [3]: wait_upvr (readonly)
            [4]: pcall_upvr (readonly)
            [5]: Disconnect_upvr (readonly)
            [6]: Kill_upvr (readonly)
            [7]: Kick_upvr (readonly)
            [8]: LocalPlayer_upvr (readonly)
            [9]: selected_upvr (readonly)
            [10]: game_upvr (readonly)
            [11]: Service_upvr (readonly)
            [12]: type_upvr (readonly)
            [13]: math_upvr (readonly)
            [14]: typeof_upvr (readonly)
            [15]: rawequal_upvr (readonly)
        ]]
        local var60_upvw = false
        local function idleTamper_upvr(arg1_5) -- Line 164, Named "idleTamper"
            --[[ Upvalues[9]:
                [1]: var60_upvw (read and write)
                [2]: Detected_upvr (copied, readonly)
                [3]: tostring_upvr (copied, readonly)
                [4]: wait_upvr (copied, readonly)
                [5]: pcall_upvr (copied, readonly)
                [6]: Disconnect_upvr (copied, readonly)
                [7]: Kill_upvr (copied, readonly)
                [8]: Kick_upvr (copied, readonly)
                [9]: LocalPlayer_upvr (copied, readonly)
            ]]
            if var60_upvw then
            else
                var60_upvw = true
                Detected_upvr("crash", "Tamper Protection 0xC0FA6; "..tostring_upvr(arg1_5).."; ")
                wait_upvr(1)
                pcall_upvr(Disconnect_upvr, "Adonis_0xC0FA6")
                pcall_upvr(Kill_upvr, "Adonis_0xC0FA6")
                pcall_upvr(Kick_upvr, LocalPlayer_upvr, "Adonis_0xC0FA6")
            end
        end
        if selected_upvr then
        else
            if not game_upvr:IsLoaded() then
                game_upvr.Loaded:Wait()
            end
            if not LocalPlayer_upvr.Character and Service_upvr.Players.CharacterAutoLoads then
                LocalPlayer_upvr.CharacterAdded:Wait()
            end
            local var61_upvw = false
            task.spawn(pcall_upvr, function() -- Line 190
                --[[ Upvalues[3]:
                    [1]: Service_upvr (copied, readonly)
                    [2]: LocalPlayer_upvr (copied, readonly)
                    [3]: var61_upvw (read and write)
                ]]
                local any_UnWrap_result1_upvr = Service_upvr.UnWrap(Service_upvr.NetworkClient)
                local ClientReplicator_upvr = any_UnWrap_result1_upvr.ClientReplicator
                if #any_UnWrap_result1_upvr:GetChildren() == 1 and #any_UnWrap_result1_upvr:GetDescendants() == 1 and any_UnWrap_result1_upvr:GetChildren()[1] == ClientReplicator_upvr and any_UnWrap_result1_upvr:GetDescendants()[1] == ClientReplicator_upvr and any_UnWrap_result1_upvr:FindFirstChild("ClientReplicator") == ClientReplicator_upvr and any_UnWrap_result1_upvr:FindFirstChildOfClass("ClientReplicator") == ClientReplicator_upvr and any_UnWrap_result1_upvr:FindFirstChildWhichIsA("ClientReplicator") == ClientReplicator_upvr and ClientReplicator_upvr:FindFirstAncestor("NetworkClient") == any_UnWrap_result1_upvr then
                    local var66_upvw
                    var66_upvw = any_UnWrap_result1_upvr.DescendantRemoving:Connect(function(arg1_6) -- Line 205
                        --[[ Upvalues[6]:
                            [1]: ClientReplicator_upvr (readonly)
                            [2]: any_UnWrap_result1_upvr (readonly)
                            [3]: Service_upvr (copied, readonly)
                            [4]: LocalPlayer_upvr (copied, readonly)
                            [5]: var66_upvw (read and write)
                            [6]: var61_upvw (copied, read and write)
                        ]]
                        if arg1_6 == ClientReplicator_upvr and arg1_6.Parent == any_UnWrap_result1_upvr and arg1_6:IsA("NetworkReplicator") and arg1_6:GetPlayer() == Service_upvr.UnWrap(LocalPlayer_upvr) then
                            var66_upvw:Disconnect()
                            var61_upvw = true
                        end
                    end)
                end
            end)
            while true do
                local Idled = Service_upvr.UnWrap(LocalPlayer_upvr).Idled
                local Enabled_upvr = arg1_4.Enabled
                local any_Connect_result1 = Idled:Connect(function(arg1_7) -- Line 222
                    --[[ Upvalues[7]:
                        [1]: type_upvr (copied, readonly)
                        [2]: idleTamper_upvr (readonly)
                        [3]: Enabled_upvr (readonly)
                        [4]: var61_upvw (read and write)
                        [5]: Detected_upvr (copied, readonly)
                        [6]: math_upvr (copied, readonly)
                        [7]: tostring_upvr (copied, readonly)
                    ]]
                    if type_upvr(arg1_7) ~= "number" or 0 >= arg1_7 then
                        idleTamper_upvr("Invalid time data")
                    elseif 1800 < arg1_7 and Enabled_upvr ~= false and not var61_upvw then
                        Detected_upvr("kick", "Anti-idle detected. "..tostring_upvr(math_upvr.ceil(arg1_7 / 60) - 20).." minutes above maximum possible Roblox value")
                    end
                end)
                if type_upvr(any_Connect_result1) ~= "userdata" or not rawequal_upvr(typeof_upvr(any_Connect_result1), "RBXScriptConnection") or any_Connect_result1.Connected ~= true or not rawequal_upvr(type_upvr(any_Connect_result1.Disconnect), "function") or not rawequal_upvr(typeof_upvr(Idled), "RBXScriptSignal") or not rawequal_upvr(type_upvr(Idled.Connect), "function") or not rawequal_upvr(type_upvr(Idled.Wait), "function") then
                    idleTamper_upvr("Userdata disrepencies detected")
                end
                task.wait(200 + math_upvr.random() * 5)
                any_Connect_result1:Disconnect()
                if var61_upvw then return end
            end
        end
    end
    function tbl.HumanoidState() -- Line 255
        --[[ Upvalues[5]:
            [1]: wait_upvr (readonly)
            [2]: Service_upvr (readonly)
            [3]: Enum_upvr (readonly)
            [4]: rawequal_upvr (readonly)
            [5]: Detected_upvr (readonly)
        ]]
        wait_upvr(1)
        local Humanoid = Service_upvr.Player.Character:WaitForChild("Humanoid", 2)
        if not Humanoid then
            Humanoid = Service_upvr.Player.Character:FindFirstChildOfClass("Humanoid")
        end
        local var72_upvw = true
        if Humanoid then
            local var74_upvw
            var74_upvw = Humanoid.StateChanged:Connect(function(arg1_8, arg2) -- Line 261
                --[[ Upvalues[5]:
                    [1]: var72_upvw (read and write)
                    [2]: var74_upvw (read and write)
                    [3]: Enum_upvr (copied, readonly)
                    [4]: rawequal_upvr (copied, readonly)
                    [5]: Detected_upvr (copied, readonly)
                ]]
                if not var72_upvw then
                    var74_upvw:Disconnect()
                end
                if rawequal_upvr(arg2, Enum_upvr.HumanoidStateType.StrafingNoPhysics) and var72_upvw then
                    var72_upvw = false
                    Detected_upvr("kill", "NoClipping")
                    var74_upvw:Disconnect()
                end
            end)
            while Humanoid and Humanoid.Parent and Humanoid.Parent.Parent and var72_upvw and wait_upvr(0.1) do
                if Enum_upvr.HumanoidStateType.StrafingNoPhysics ~= Enum_upvr.HumanoidStateType.StrafingNoPhysics or not rawequal_upvr(Enum_upvr.HumanoidStateType.StrafingNoPhysics, Enum_upvr.HumanoidStateType.StrafingNoPhysics) then
                    Detected_upvr("crash", "Enum tampering detected")
                elseif rawequal_upvr(Humanoid:GetState(), Enum_upvr.HumanoidStateType.StrafingNoPhysics) and var72_upvw then
                    var72_upvw = false
                    Detected_upvr("kill", "NoClipping")
                end
            end
        end
    end
    function tbl.AntiCoreGui() -- Line 286
    end
    local Instance_upvr = Instance
    local ipairs_upvr = ipairs
    local Variables_upvr = Client_upvr.Variables
    local loadstring_upvr = loadstring
    local setmetatable_upvr = setmetatable
    local rawget_upvr = rawget
    local warn_upvr = warn
    function tbl.MainDetection() -- Line 291
        --[[ Upvalues[29]:
            [1]: Service_upvr (readonly)
            [2]: os_upvr (readonly)
            [3]: Instance_upvr (readonly)
            [4]: string_upvr (readonly)
            [5]: pcall_upvr (readonly)
            [6]: selected_upvr (readonly)
            [7]: Detected_upvr (readonly)
            [8]: ipairs_upvr (readonly)
            [9]: tostring_upvr (readonly)
            [10]: Variables_upvr (readonly)
            [11]: Enum_upvr (readonly)
            [12]: rawequal_upvr (readonly)
            [13]: type_upvr (readonly)
            [14]: Disconnect_upvr (readonly)
            [15]: Kill_upvr (readonly)
            [16]: Kick_upvr (readonly)
            [17]: LocalPlayer_upvr (readonly)
            [18]: pairs_upvr (readonly)
            [19]: var33_upvw (read and write)
            [20]: Client_upvr (readonly)
            [21]: typeof_upvr (readonly)
            [22]: loadstring_upvr (readonly)
            [23]: setmetatable_upvr (readonly)
            [24]: rawget_upvr (readonly)
            [25]: getmetatable_upvr (readonly)
            [26]: xpcall_upvr (readonly)
            [27]: math_upvr (readonly)
            [28]: workspace_upvr (readonly)
            [29]: warn_upvr (readonly)
        ]]
        local any_clock_result1_upvw_2 = os_upvr.clock()
        local tbl_2_upvr = {"current identity is [0789]", "gui made by kujo", "tetanus reloaded hooked", "hookmetamethod", "hookfunction", "HttpGet", "^Chunk %w+, at Line %d+", "reviz admin", "iy is already loaded", "infinite yield is already loaded", "infinite yield is already", "iy_debug", "returning json", "shattervast", "failed to parse json", "newcclosure", "getrawmetatable", "setrawmetatable", "getnamecallmethod", "setnamecallmethod", "gethui", "isreadonly", "setreadonly", "isfile", "writefile", "appendfile", "delfile", "readfile", "loadfile", "makefolder", "delfolder", "listfiles", "secure_call", "getsynasset", "getcustomasset", "cloneref", "getspecialinfo", "saveinstance", "protect_gui", "unprotect_gui", "rconsoleprint", "rconsoleinfo", "rconsolewarn", "rconsoleerr", "rconsoleclear", "rconsolename", "rconsoleinput", "checkcaller", "islclosure", "getscriptclosure", "getscripthash", "getcallingscript", "getgenv", "getsenv", "getrenv", "getmenv", "gettenv", "identifyexecutor", "getnilinstances", "getconnections", "getloadedmodules", "firesignal", "fireproximityprompt", "firetouchinterest", "setsimulationradius", "getsimulationradius", "sethiddenproperty", "gethiddenproperty", "setscriptable", "setclipboard", "getconstants", "getconstant", "setconstant", "getupvalues", "getupvalue", "setupvalue", "getprotos", "getproto", "setproto", "getstack", "setstack", "getregistry", "cache_replace", "cache_invalidate", "get_thread_identity", "set_thread_identity", "setthreadcontext", "write_clipboard", "replicatesignal", "hooksignal", "queue_on_teleport", "create_secure_function", "run_secure_function", "Kill by Avexus#1234 initialized", "Depricated & Drop Support on", "Couldn't find target with input:", "Found target with input:", "Couldn't find the target's root part%. :[", "HookMT", "UNC Environment Check"}
        local tbl_upvr = {5032588119}
        local function check_upvr(arg1_9) -- Line 420, Named "check"
            --[[ Upvalues[2]:
                [1]: string_upvr (copied, readonly)
                [2]: tbl_2_upvr (readonly)
            ]]
            if string_upvr.find(string_upvr.lower(arg1_9), "failed to load", 1, true) or string_upvr.find(string_upvr.lower(arg1_9), "meshcontentprovider failed to process", 1, true) or string_upvr.find(string_upvr.lower(arg1_9), "unknown 'active' animation:", 1, true) then
                return false
            end
            for _, v_2 in tbl_2_upvr do
                if string_upvr.match(string_upvr.lower(arg1_9), string_upvr.lower(v_2)) or string_upvr.match(arg1_9, v_2) then
                    return true
                end
            end
        end
        local FindService_upvr = Service_upvr.DataModel.FindService
        local DataModel_upvr = Service_upvr.DataModel
        local function checkServ() -- Line 434
            --[[ Upvalues[6]:
                [1]: Service_upvr (copied, readonly)
                [2]: pcall_upvr (copied, readonly)
                [3]: selected_upvr (copied, readonly)
                [4]: FindService_upvr (readonly)
                [5]: DataModel_upvr (readonly)
                [6]: Detected_upvr (copied, readonly)
            ]]
            if not Service_upvr.GuiService:IsTenFootInterface() and not Service_upvr.VRService.VREnabled and not Service_upvr.UserInputService.GamepadEnabled and not Service_upvr.UserInputService.TouchEnabled then
                if not pcall_upvr(function() -- Line 441
                    --[[ Upvalues[4]:
                        [1]: selected_upvr (copied, readonly)
                        [2]: FindService_upvr (copied, readonly)
                        [3]: DataModel_upvr (copied, readonly)
                        [4]: Detected_upvr (copied, readonly)
                    ]]
                    if not selected_upvr and (FindService_upvr(DataModel_upvr, "VirtualUser") or FindService_upvr(DataModel_upvr, "VirtualInputManager") or FindService_upvr(DataModel_upvr, "UGCValidationService")) then
                        Detected_upvr("crash", "Disallowed Services Detected")
                    end
                end) then
                    Detected_upvr("kick", "Disallowed Services Finding Error")
                end
            end
        end
        local function so
        
