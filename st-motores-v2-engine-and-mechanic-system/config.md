# Config

```lua
Config = {

Locale = 'en', -- 'es' or 'en'

-------------------------------------------------------------
-- FRAMEWORK SELECTION
-- Set Framework to 'ESX' or 'QBCore'
-------------------------------------------------------------
Framework = 'auto', -- 'auto' (detect automatically), 'ESX', 'QBCore' or 'QBox'

-------------------------------------------------------------
-- ESX OPTIONS (only used when Framework = 'ESX')
-------------------------------------------------------------
NewESX = true, -- true = es_extended export, false = esx:getSharedObject event

-------------------------------------------------------------
-- IMPORTANT  
-- All parts need to be added to inventory
-- Custom vehicle sounds for engines (https://www.gta5-mods.com/vehicles/brabus-inspired-custom-engine-sound-add-on-sound)
-------------------------------------------------------------

WhitelistedJobs = { -- Put jobs you want to use mechanic_tools
    'mechanic',
   -- 'mechanic',  --- example 
   -- 'fastcustoms' --- example no quotes, no commas, just add the job name and it will work
},

-------------------------------------------------------------
-- WORKSHOP NAME ON THE TABLET (lock screen)
-- Write the name you want to display where it says "mechanical work"
-- If left as '', it will use the framework's job label automatically
-------------------------------------------------------------
WorkshopLabel = '', -- Example: 'SRT Customs', 'Mechanic Workshop', 'Speed Hunters'

UsingCoreInventory = false, -- Enables part removal and gives back items with saved health (ESX only)

WearRate = 200000, -- The rate parts wear off (Higher the value less wear on the parts)
UseMiles = false, -- If set to false it will use kilometers
UseRelativeValues = true, -- If set to true cars performance wouldn't be affected with stock parts.
UseT1gerMechanic = false, -- If set to true Vehicles will use the CarJack and Lift from t1ger_mechanic script.
DetectDistance = 3.0, -- Distance to detect vehicles
OnlyOwnedVehicles = false, -- Script excludes not owned cars

--Times to repair/install certain parts in milliseconds
EngineRepairTime = 10000, 
EngineInstallTime = 15000,

TurboRepairTime = 10000, 
TurboInstallTime = 15000,

NitroInstallTime = 10000,

OilInstallTime = 5000,

TransmissionInstallTime = 14000,
TransmissionRepairTime = 10000,

TireRepairTime = 3000,
TireInstallTime = 3000,

BreaksInstallTime = 4000,
BreaksRepairTime = 4000,

SuspensionInstallTime = 5000,
SuspensionRepairTime = 5000,

SparkPlugsInstallTime = 5000,
SparkPlugsRepairTime = 5000,

StancerInstallTime = 5000,
StancerRepairTime = 5000,

--Manual Transmission Keys
ShiftUp = 'LEFTSHIFT',
ShiftDown = 'LEFTCTRL',


-- Grades/Ranks required to access the Boss Menu
BossGrades = {3, 4},

--Check engine, Low oil, Mileage location on screen
InfoBottom = 1,
InfoRight = 1,


-- Parts of vehicle certain conditions can access
BearHandsAccessCommand = 'inspect',

-- Command for players to open the stancer menu from inside their vehicle
StanceCommand = 'stance', -- Change this to your preferred command

BearHandsAccess = {
    ['oil'] = true
},

ToolBoxAccess = {
	['oil'] = true,
	['nitro'] = true,
    ['tires'] = true,
	['sparkplugs'] = true
},

MechanicToolsAccess = {
    ['oil'] = true,
	['nitro'] = true,
    ['tires'] = true,
	['brakes'] = true,
    ['suspension'] = true,
	['sparkplugs'] = true,
    ['stancer'] = true
},

MechanicWorkshopAccess = {
    ['oil'] = true,
    ['nitro'] = true,
    ['tires'] = true,
    ['brakes'] = true,
    ['suspension'] = true,
    ['engine'] = true,
    ['transmission'] = true,
    ['turbo'] = true,
	['sparkplugs'] = true,
    ['stancer'] = true
},


Turbos = {

    ['turbo_lvl_1'] = {
        label = "Primario",
        usability = {exclusive = {}, vehicletypes = {}}, 
        power = 10.0,
        durability = 50.0,
        repair = {
            ['iron'] = {amount = 10, label = "Hierro", reusable = false}
        }
    },

    ['turbo_lvl_2'] = {
        label = "Secundario", 
        usability = {exclusive = {}, vehicletypes = {}}, 
        power = 12.0,
        durability = 30.0,
        repair = {
            ['iron'] = {amount = 20, label = "Hierro", reusable = false},
            ['aluminum'] = {amount = 20, label = "Aluminio", reusable = false}
        }
    },
    ['turbo_lvl_3'] = {
        label = "Carrett", 
        usability = {exclusive = {}, vehicletypes = {}}, 
        power = 14.0,
        durability = 25.0,
        repair = {
            ['iron'] = {amount = 20, label = "Hierro", reusable = false},
            ['aluminum'] = {amount = 20, label = "Aluminio", reusable = false}
        }
    },
    ['turbo_lvl_4'] = {
        label = "Melett", 
        usability = {exclusive = {}, vehicletypes = {}}, 
        power = 16.0,
        durability = 20.0,
        repair = {
            ['iron'] = {amount = 20, label = "Hierro", reusable = false},
            ['aluminum'] = {amount = 20, label = "Aluminio", reusable = false}
        }
    },
    ['turbo_lvl_5'] = {
        label = "Holset", 
        usability = {exclusive = {}, vehicletypes = {}}, 
        power = 18.0,
        durability = 15.0,
        repair = {
            ['iron'] = {amount = 20, label = "Hierro", reusable = false},
            ['aluminum'] = {amount = 20, label = "Aluminio", reusable = false}
        }
    },
    ['turbo_lvl_6'] = {
        label = "Melett 2", 
        usability = {exclusive = {}, vehicletypes = {}}, 
        power = 50.0,
        durability = 90.0,
        repair = {
            ['iron'] = {amount = 20, label = "Hierro", reusable = false},
            ['aluminum'] = {amount = 20, label = "Aluminio", reusable = false}
        }
    },
    ['turbo_aisin'] = {
        label = "Aisin", 
        usability = {exclusive = {}, vehicletypes = {}}, 
        power = 18.0,
        durability = 15.0,
        repair = {
            ['iron'] = {amount = 20, label = "Hierro", reusable = false},
            ['aluminum'] = {amount = 20, label = "Aluminio", reusable = false}
        }
    },
    ['turbo_comin'] = {
        label = "Comin", 
        usability = {exclusive = {}, vehicletypes = {}}, 
        power = 18.0,
        durability = 15.0,
        repair = {
            ['iron'] = {amount = 20, label = "Hierro", reusable = false},
            ['aluminum'] = {amount = 20, label = "Aluminio", reusable = false}
        }
    },
    ['turbo_garrett'] = {
        label = "Garrentt", 
        usability = {exclusive = {}, vehicletypes = {}}, 
        power = 18.0,
        durability = 15.0,
        repair = {
            ['iron'] = {amount = 20, label = "Hierro", reusable = false},
            ['aluminum'] = {amount = 20, label = "Aluminio", reusable = false}
        }
    },
    ['turbo_gren'] = {
        label = "Green", 
        usability = {exclusive = {}, vehicletypes = {}}, 
        power = 18.0,
        durability = 15.0,
        repair = {
            ['iron'] = {amount = 20, label = "Hierro", reusable = false},
            ['aluminum'] = {amount = 20, label = "Aluminio", reusable = false}
        }
    },
    ['turbo_hks'] = {
        label = "HKS", 
        usability = {exclusive = {}, vehicletypes = {}}, 
        power = 18.0,
        durability = 15.0,
        repair = {
            ['iron'] = {amount = 20, label = "Hierro", reusable = false},
            ['aluminum'] = {amount = 20, label = "Aluminio", reusable = false}
        }
    },
    ['turbo_ihi'] = {
        label = "IHI", 
        usability = {exclusive = {}, vehicletypes = {}}, 
        power = 18.0,
        durability = 15.0,
        repair = {
            ['iron'] = {amount = 20, label = "Hierro", reusable = false},
            ['aluminum'] = {amount = 20, label = "Aluminio", reusable = false}
        }
    },
    ['turbo_loader'] = {
        label = "Loader", 
        usability = {exclusive = {}, vehicletypes = {}}, 
        power = 18.0,
        durability = 15.0,
        repair = {
            ['iron'] = {amount = 20, label = "Hierro", reusable = false},
            ['aluminum'] = {amount = 20, label = "Aluminio", reusable = false}
        }
    },
    ['turbo_purple'] = {
        label = "Purple", 
        usability = {exclusive = {}, vehicletypes = {}}, 
        power = 18.0,
        durability = 15.0,
        repair = {
            ['iron'] = {amount = 20, label = "Hierro", reusable = false},
            ['aluminum'] = {amount = 20, label = "Aluminio", reusable = false}
        }
    },
    ['turbo_red'] = {
        label = "Red", 
        usability = {exclusive = {}, vehicletypes = {}}, 
        power = 18.0,
        durability = 15.0,
        repair = {
            ['iron'] = {amount = 20, label = "Hierro", reusable = false},
            ['aluminum'] = {amount = 20, label = "Aluminio", reusable = false}
        }
    }
    },

NitroKey = 'LEFTSHIFT',

Nitros = {

    ['nos'] = {
        label = "Nitro", 
        usability = {exclusive = {}, vehicletypes = {}},
        power = 130.0,
        durability = 20.0
    },
    
    ['nox'] = {
        label = "Nitro 2", 
        usability = {exclusive = {}, vehicletypes = {}},
        power = 330.0,
        durability = 70.0
    }

},

Transmissions = {

    ['stock_transmission'] = {
        label = "Transmision", 
        usability = {exclusive = {}, vehicletypes = {}},
        shiftingtime = 0.9,
        drivingwheels = 'DEFAULT',
        durability = 70.0,
        manual = false,
        repair = {}
    },
    
    ['race_transmission'] = {
        label = "Racing", 
        usability = {exclusive = {}, vehicletypes = {}},
        shiftingtime = 3.0,
        drivingwheels = 'RWD',
        durability = 40.0,
        manual = false,
        repair = {
                ['iron'] = {amount = 14, label = "Hierro", reusable = false},
                ['rubber'] = {amount = 17, label = "Goma", reusable = false},
                ['aluminum'] = {amount = 16, label = "Aluminio", reusable = false}
            }
    },
    ['race_transmission_4wd'] = {
        label = "Transmision 4X4", 
        usability = {exclusive = {}, vehicletypes = {}},
        shiftingtime = 3.0,
        drivingwheels = 'AWD',
        durability = 30.0,
        manual = false,
        repair = {
                ['iron'] = {amount = 18, label = "Hierro", reusable = false},
                ['rubber'] = {amount = 15, label = "Goma", reusable = false},
                ['aluminum'] = {amount = 19, label = "Aluminio", reusable = false}
            }
    },
    
    ['race_transmission_fwd'] = {
        label = "Transmision FWD", 
        usability = {exclusive = {}, vehicletypes = {}},
        shiftingtime = 3.0,
        drivingwheels = 'FWD',
        durability = 40.0,
        manual = false,
        repair = {
                ['iron'] = {amount = 15, label = "Hierro", reusable = false},
                ['rubber'] = {amount = 13, label = "Goma", reusable = false},
                ['aluminum'] = {amount = 14, label = "Aluminio", reusable = false}
            }
    },
    ['race_transmission_trip'] = {
        label = "Tiptronic", 
        usability = {exclusive = {}, vehicletypes = {}},
        shiftingtime = 3.0,
        drivingwheels = 'FWD',
        durability = 30.0,
        manual = false,
        repair = {
                ['iron'] = {amount = 18, label = "Hierro", reusable = false},
                ['rubber'] = {amount = 15, label = "Goma", reusable = false},
                ['aluminum'] = {amount = 19, label = "Aluminio", reusable = false}
            }
    },
    ['race_transmission_cvt'] = {
        label = "Transmision CVT", 
        usability = {exclusive = {}, vehicletypes = {}},
        shiftingtime = 3.0,
        drivingwheels = 'AWD',
        durability = 30.0,
        manual = false,
        repair = {
                ['iron'] = {amount = 18, label = "Hierro", reusable = false},
                ['rubber'] = {amount = 15, label = "Goma", reusable = false},
                ['aluminum'] = {amount = 19, label = "Aluminio", reusable = false}
            }
    },
    ['race_transmission_pla'] = {
        label = "Platino", 
        usability = {exclusive = {}, vehicletypes = {}},
        shiftingtime = 3.0,
        drivingwheels = 'AWD',
        durability = 30.0,
        manual = false,
        repair = {
                ['iron'] = {amount = 18, label = "Hierro", reusable = false},
                ['rubber'] = {amount = 15, label = "Goma", reusable = false},
                ['aluminum'] = {amount = 19, label = "Aluminio", reusable = false}
            }
    }
},

Suspensions = {

    ['stock_suspension'] = {
        label = "Fabrica", 
        usability = {exclusive = {}, vehicletypes = {}},
        height = 0,
        traction = 0,
        durability = 70.0,
        repair = {
                ['iron'] = {amount = 14, label = "Hierro", reusable = false},
                ['rubber'] = {amount = 12, label = "Goma", reusable = false}
            }
    },

    ['race_suspension'] = {
        label = "Racing", 
        usability = {exclusive = {}, vehicletypes = {}},
        height = -0.04,
        traction = 1.0,
        durability = 40.0,
        repair = {
                ['iron'] = {amount = 17, label = "Hierro", reusable = false},
                ['rubber'] = {amount = 15, label = "Goma", reusable = false}
            }
    },

    ['race_suspension_yoyo'] = {
        label = "Yoyos", 
        usability = {exclusive = {}, vehicletypes = {}},
        height = -0.04,
        traction = 1.0,
        durability = 40.0,
        repair = {
                ['iron'] = {amount = 17, label = "Hierro", reusable = false},
                ['rubber'] = {amount = 15, label = "Goma", reusable = false}
            }
    },
    ['race_suspension_hy'] = {
        label = "Hidraulica", 
        usability = {exclusive = {}, vehicletypes = {}},
        height = -0.04,
        traction = 1.0,
        durability = 40.0,
        repair = {
                ['iron'] = {amount = 17, label = "Hierro", reusable = false},
                ['rubber'] = {amount = 15, label = "Goma", reusable = false}
            }
    },

    ['race_suspension_inv'] = {
        label = "Invertida", 
        usability = {exclusive = {}, vehicletypes = {}},
        height = -0.04,
        traction = 1.0,
        durability = 40.0,
        repair = {
                ['iron'] = {amount = 17, label = "Hierro", reusable = false},
                ['rubber'] = {amount = 15, label = "Goma", reusable = false}
            }
    },

    ['race_suspension_gol'] = {
        label = "Gold", 
        usability = {exclusive = {}, vehicletypes = {}},
        height = -0.04,
        traction = 1.0,
        durability = 40.0,
        repair = {
                ['iron'] = {amount = 17, label = "Hierro", reusable = false},
                ['rubber'] = {amount = 15, label = "Goma", reusable = false}
            }
    },
    ['race_suspension_black'] = {
        label = "Invertida-Black", 
        usability = {exclusive = {}, vehicletypes = {}},
        height = -0.04,
        traction = 1.0,
        durability = 40.0,
        repair = {
                ['iron'] = {amount = 17, label = "Hierro", reusable = false},
                ['rubber'] = {amount = 15, label = "Goma", reusable = false}
            }
    },
    ['race_suspension_blackblo'] = {
        label = "Black/Doble", 
        usability = {exclusive = {}, vehicletypes = {}},
        height = -0.04,
        traction = 1.0,
        durability = 40.0,
        repair = {
                ['iron'] = {amount = 17, label = "Hierro", reusable = false},
                ['rubber'] = {amount = 15, label = "Goma", reusable = false}
            }
    },
    ['race_suspension_blue'] = {
        label = "Azules", 
        usability = {exclusive = {}, vehicletypes = {}},
        height = -0.04,
        traction = 1.0,
        durability = 40.0,
        repair = {
                ['iron'] = {amount = 17, label = "Hierro", reusable = false},
                ['rubber'] = {amount = 15, label = "Goma", reusable = false}
            }
    },
    ['race_suspension_cobeblack'] = {
        label = "Coberst", 
        usability = {exclusive = {}, vehicletypes = {}},
        height = -0.04,
        traction = 1.0,
        durability = 40.0,
        repair = {
                ['iron'] = {amount = 17, label = "Hierro", reusable = false},
                ['rubber'] = {amount = 15, label = "Goma", reusable = false}
            }
    },
    ['race_suspension_cobegold'] = {
        label = "Cober/tint", 
        usability = {exclusive = {}, vehicletypes = {}},
        height = -0.04,
        traction = 1.0,
        durability = 40.0,
        repair = {
                ['iron'] = {amount = 17, label = "Hierro", reusable = false},
                ['rubber'] = {amount = 15, label = "Goma", reusable = false}
            }
    },
    ['race_suspension_emble'] = {
        label = "Emblematica", 
        usability = {exclusive = {}, vehicletypes = {}},
        height = -0.04,
        traction = 1.0,
        durability = 40.0,
        repair = {
                ['iron'] = {amount = 17, label = "Hierro", reusable = false},
                ['rubber'] = {amount = 15, label = "Goma", reusable = false}
            }
    },
    ['race_suspension_tuninghks'] = {
        label = "Tintorino", 
        usability = {exclusive = {}, vehicletypes = {}},
        height = -0.04,
        traction = 1.0,
        durability = 40.0,
        repair = {
                ['iron'] = {amount = 17, label = "Hierro", reusable = false},
                ['rubber'] = {amount = 15, label = "Goma", reusable = false}
            }
         }
},

Stancers = {

    ['race_stancer'] = {
        label = "Camber ", 
        usability = {exclusive = {}, vehicletypes = {}},
        height = 0.0,       -- Altura normal (el usuario ajusta con el slider)
        camber = -0.20,     -- Camber leve
        durability = 40.0,
        repair = {
                ['iron'] = {amount = 17, label = "Hierro", reusable = false},
                ['rubber'] = {amount = 15, label = "Goma", reusable = false}
            }
    },
},


Oils = {

    ['stock_oil'] = {label = "Corriente", usability = {exclusive = {}, vehicletypes = {}}, durability = 0.01},
    ['shell_oil'] = {label = "Shell", usability = {exclusive = {}, vehicletypes = {}}, durability = 20.0},
    ['a_oil'] = {label = "MOTUL", usability = {exclusive = {}, vehicletypes = {}}, durability = 22.0},
    ['b_oil'] = {label = "Uqui Moly", usability = {exclusive = {}, vehicletypes = {}}, durability = 20.0},
    ['c_oil'] = {label = "Total", usability = {exclusive = {}, vehicletypes = {}}, durability = 20.5},
    ['d_oil'] = {label = "Valvoline", usability = {exclusive = {}, vehicletypes = {}}, durability = 21.0},
    ['e_oil'] = {label = "Repsol", usability = {exclusive = {}, vehicletypes = {}}, durability = 22.0},
    ['sf_oil'] = {label = "Quaker State", usability = {exclusive = {}, vehicletypes = {}}, durability = 20.7},
    ['barfu_oil'] = {label = "Bardahl Formula", usability = {exclusive = {}, vehicletypes = {}}, durability = 22.0},
    ['barred_oil'] = {label = "Bardahl Red", usability = {exclusive = {}, vehicletypes = {}}, durability = 22.0},
    ['barye_oil'] = {label = "Bardahl Yellow", usability = {exclusive = {}, vehicletypes = {}}, durability = 22.0},
    ['corrien_oil'] = {label = "Corriente", usability = {exclusive = {}, vehicletypes = {}}, durability = 22.0},
    ['eurol_oil'] = {label = "Eurol", usability = {exclusive = {}, vehicletypes = {}}, durability = 22.0},
    ['helix_oil'] = {label = "Helix", usability = {exclusive = {}, vehicletypes = {}}, durability = 22.0},
    ['masterr_oil'] = {label = "master-oil", usability = {exclusive = {}, vehicletypes = {}}, durability = 22.0},
    ['purple_oil'] = {label = "Purple", usability = {exclusive = {}, vehicletypes = {}}, durability = 22.0}

},

Engines = {

    ['stock_engine'] = {
        label = "Motor ", 
        power = 0.0,
        durability = 80.0,
        usability = {exclusive = {}, vehicletypes = {}},
        sound = "DEFAULT",
        repair = {
            ['iron'] = {amount = 20, label = "Hierro", reusable = false},
            ['piston'] = {amount = 14, label = "Piston", reusable = false}
        }
    }, 

    ['demonengine'] = {label = "Motor V8", power = 19.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "brabus850", repair = {['iron'] = {amount = 25, label = "Hierro", reusable = false}, ['piston'] = {amount = 18, label = "Piston", reusable = false}}}, 
    ['2jzengine'] = {label = "Motor 2JZ", power = 18.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "toysupmk4", repair = {['iron'] = {amount = 20, label = "Hierro", reusable = false}, ['piston'] = {amount = 16, label = "Piston", reusable = false}}},
    ['lambov10'] = {label = "Lambo V10", power = 18.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "lambov10", repair = {['iron'] = {amount = 30, label = "Hierro", reusable = false}, ['piston'] = {amount = 20, label = "Piston", reusable = false}}}, 
    ['musv8'] = {label = "Mustang V8", power = 17.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "musv8", repair = {['iron'] = {amount = 30, label = "Hierro", reusable = false}, ['piston'] = {amount = 16, label = "Piston", reusable = false}}}, 
    ['shonen'] = {label = "Shonen", power = 18.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "shonen", repair = {['iron'] = {amount = 20, label = "Hierro", reusable = false}, ['piston'] = {amount = 16, label = "Piston", reusable = false}}}, 
    ['rotary7'] = {label = "Rotary", power = 18.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "rotary7", repair = {['iron'] = {amount = 20, label = "Hierro", reusable = false}, ['piston'] = {amount = 13, label = "Piston", reusable = false}}}, 
    ['m297zonda'] = {label = "Zonda M297", power = 20.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "m297zonda", repair = {['iron'] = {amount = 30, label = "Hierro", reusable = false}, ['piston'] = {amount = 20, label = "Piston", reusable = false}}},
    ['m158huayra'] = {label = "m158huayra", power = 22.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "m158huayra", repair = {['iron'] = {amount = 22, label = "Hierro", reusable = false}, ['piston'] = {amount = 16, label = "Piston", reusable = false}}}, 
    ['k20a'] = {label = "Honda K20", power = 20.3, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "k20a", repair = {['iron'] = {amount = 20, label = "Hierro", reusable = false}, ['piston'] = {amount = 14, label = "Piston", reusable = false}}}, 
    ['gt3flat6'] = {label = "gt3flat6", power = 20.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "gt3flat6", repair = {['iron'] = {amount = 20, label = "Hierro", reusable = false}, ['piston'] = {amount = 16, label = "Piston", reusable = false}}},
    ['predatorv8'] = {label = "Predator V8", power = 19.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "predatorv8", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['aq2jzgterace'] = {label = "2JZ Tuning", power = 20.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "aq2jzgterace", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['evoixsound'] = {label = "Evo", power = 20.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "evoixsound", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['cammedcharger'] = {label = "Charger", power = 21.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "cammedcharger", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['suzukigsxr1k'] = {label = "Suzuki GSX", power = 13.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "suzukigsxr1k", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['ktm1290r'] = {label = "KTM", power = 13.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "ktm1290r", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['szkgsxryoshimuraeng'] = {label = "Yoshimuraeng", power = 10.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "szkgsxryoshimuraeng", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['918spyeng'] = {label = "918", power = 20.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "918spyeng", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['brabus850'] = {label = "Brabus-850", power = 19.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "brabus850", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['f136'] = {label = "F136", power = 18.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "f136", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['wrxrllyeng'] = {label = "Subaru", power = 20.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "wrxrllyeng", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['gt3rstun'] = {label = "GT3", power = 19.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "gt3rstun", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['ea888'] = {label = "Volkswagen", power = 18.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "ea888", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['audiea855'] = {label = "Audi", power = 20.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "audiea855", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['k20c'] = {label = "K20C", power = 21.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "k20c", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['r34sound'] = {label = "RB26 Tuning", power = 20.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "r34sound", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['r35sound'] = {label = "R35", power = 18.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "r35sound", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['mbnzc63eng'] = {label = "Mercedes C63", power = 18.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "mbnzc63eng", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['b58b30'] = {label = "TwoJZ New", power = 19.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "b58b30", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['gallardov10'] = {label = "Gallardo", power = 20.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "gallardov10", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['aq03ej257'] = {label = "Subaru EJ257", power = 20.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "aq03ej257", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['aq14nisvq37vhrt'] = {label = "Nissan VQ37VHR", power = 18.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "aq14nisvq37vhrt", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['aq22honb18c'] = {label = "Honda B18C", power = 19.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "aq22honb18c", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['cummins5924v'] = {label = "Dodge Cummins", power = 18.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "cummins5924v", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['npolchar'] = {label = "Dodge 6.4", power = 17.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "npolchar", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['s65b40'] = {label = "BMW S65 V8", power = 19.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "s65b40", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['aqm275amg'] = {label = "AMG M275", power = 19.6, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "aqm275amg", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['f20c'] = {label = "Honda F20C", power = 25.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "f20c", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['lg14c6vette'] = {label = "Corvette C5LS6", power = 19.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "lg14c6vette", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['lg30meramgtr'] = {label = "AMG-GTR", power = 19.2, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "lg30meramgtr", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['m840trsenna'] = {label = "McLaren Senna", power = 19.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "m840trsenna", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['n4g63t'] = {label = "Mitsubishi 4G63T", power = 19.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "n4g63t", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['porsche57v10'] = {label = "Carrera GT", power = 19.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "porsche57v10", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['gt2rx'] = {label = "Motor ", power = 60.0, durability = 90.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "gt2rx", repair = {['iron'] = {amount = 20, label = "Hierro", reusable = false}, ['piston'] = {amount = 16, label = "Piston", reusable = false}}},
    ['laferrarisound'] = {label = "La Ferrari", power = 30.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "laferrarisound", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['aq32hond16z6'] = {label = "Civic D16Z6", power = 19.2, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "aq32hond16z6", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['aventadorv12'] = {label = "Aventador v12", power = 19.2, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "lg30maventadorv12eramgtr", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['bgw16'] = {label = "BGW16", power = 19.2, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "bgw16", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['cvpiv8'] = {label = "Ford Crown", power = 19.2, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "cvpiv8", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['cw2019'] = {label = "CW2019", power = 19.2, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "cw2019", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['ecoboostv6'] = {label = "Ford 3.5L", power = 19.2, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "ecoboostv6", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['f10m5'] = {label = "BMW M5 F10", power = 19.2, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "f10m5", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['fordvoodoo'] = {label = "5.2L V8 Ford Voodoo", power = 19.2, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "fordvoodoo", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['gresleyh'] = {label = "Gresleyh", power = 19.2, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "gresleyh", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['hemisound'] = {label = "hemi v8", power = 19.2, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "hemisound", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['kc28sr180'] = {label = "SR20DET", power = 19.2, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "kc28sr180", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['kc33mitsu4g63t'] = {label = "Evo 4G63T", power = 19.2, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "kc33mitsu4g63t", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['lfasound'] = {label = "Lexus LFA V10-2", power = 19.2, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "lfasound", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['lg48lexlfa'] = {label = "Lexus LFA V10", power = 19.2, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "lg48lexlfa", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['m113k'] = {label = "Mercedes-Benz M113", power = 19.2, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "m113k", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['rb26det'] = {label = "Nissan RB", power = 19.2, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "rb26det", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['s15sound'] = {label = "Silvia S15", power = 19.2, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "s15sound", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['s85b50'] = {label = "BMW S85", power = 19.2, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "s85b50", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['skart'] = {label = "Subaru WRX-GTR", power = 19.2, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "skart", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['subaruej20'] = {label = "Subaru WRX EJ20", power = 19.2, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "subaruej20", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['ta488f154'] = {label = "Ferrari 488/F8/SF90", power = 19.2, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "ta488f154", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['zircoflow'] = {label = "Zircoflow", power = 19.2, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "zircoflow", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['ftypesound'] = {label = "F-Type R V8", power = 19.2, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "ftypesound", repair = {['iron'] = {amount = 14, label = "Hierro", reusable = false}, ['piston'] = {amount = 8, label = "Piston", reusable = false}}},
    ['p60b40'] = {label = "P60", power = 22.0, durability = 50.0, usability = {exclusive = {}, vehicletypes = {}}, sound = "p60b40", repair = {['iron'] = {amount = 10, label = "Hierro", reusable = false}, ['piston'] = {amount = 6, label = "Piston", reusable = false}}}
},
 
Tires = {

    ['stock_tires'] = {label = "Neumaticos Estandar", usability = {exclusive = {}, vehicletypes = {}}, traction = -0.04, lowspeedtraction = 0.0, durability = 80.0, repair = {['rubber'] = {amount = 15, label = "Goma", reusable = false}}},
    ['michelin_tires'] = {label = "Neumaticos Michelin", usability = {exclusive = {}, vehicletypes = {}}, traction = 2.0, lowspeedtraction = -2.7, durability = 35.0, repair = {['rubber'] = {amount = 20, label = "Goma", reusable = false}}},
    ['con_tires'] = {label = "Neumaticos Continental", usability = {exclusive = {}, vehicletypes = {}}, traction = 2.0, lowspeedtraction = -2.6, durability = 30.0, repair = {['rubber'] = {amount = 20, label = "Goma", reusable = false}}},
    ['dun_tires'] = {label = "Neumaticos Dunlop", usability = {exclusive = {}, vehicletypes = {}}, traction = 2.0, lowspeedtraction = -2.7, durability = 30.0, repair = {['rubber'] = {amount = 20, label = "Goma", reusable = false}}},
    ['go_tires'] = {label = "Neumaticos Good Year", usability = {exclusive = {}, vehicletypes = {}}, traction = 1.5, lowspeedtraction = -2.6, durability = 30.0, repair = {['rubber'] = {amount = 20, label = "Goma", reusable = false}}},
    ['apollo_tires'] = {label = "Neumaticos Apollo", usability = {exclusive = {}, vehicletypes = {}}, traction = 2.0, lowspeedtraction = -2.7, durability = 10.0, repair = {['rubber'] = {amount = 25, label = "Goma", reusable = false}}},
    ['bridgestone_tires'] = {label = "Neumaticos Bridgestone", usability = {exclusive = {}, vehicletypes = {}}, traction = 2.0, lowspeedtraction = -2.7, durability = 10.0, repair = {['rubber'] = {amount = 25, label = "Goma", reusable = false}}},
    ['falken_tires'] = {label = "Neumaticos Falken", usability = {exclusive = {}, vehicletypes = {}}, traction = 2.0, lowspeedtraction = -2.7, durability = 10.0, repair = {['rubber'] = {amount = 25, label = "Goma", reusable = false}}},
    ['offroade_tires'] = {label = "Neumaticos OffRoade", usability = {exclusive = {}, vehicletypes = {}}, traction = 2.0, lowspeedtraction = -2.7, durability = 10.0, repair = {['rubber'] = {amount = 25, label = "Goma", reusable = false}}},
    ['pirelli_tires'] = {label = "Neumaticos Pirelli", usability = {exclusive = {}, vehicletypes = {}}, traction = 2.0, lowspeedtraction = -2.7, durability = 10.0, repair = {['rubber'] = {amount = 25, label = "Goma", reusable = false}}},
    ['toyotires_tires'] = {label = "Neumaticos Toyotires", usability = {exclusive = {}, vehicletypes = {}}, traction = 2.0, lowspeedtraction = -2.7, durability = 10.0, repair = {['rubber'] = {amount = 25, label = "Goma", reusable = false}}},
    ['vhs_tires'] = {label = "Neumaticos VHS", usability = {exclusive = {}, vehicletypes = {}}, traction = 2.0, lowspeedtraction = -2.7, durability = 10.0, repair = {['rubber'] = {amount = 25, label = "Goma", reusable = false}}},
    ['racing_tires'] = {label = "Neumaticos", usability = {exclusive = {}, vehicletypes = {}}, traction = 2.0, lowspeedtraction = -2.7, durability = 30.0, repair = {['rubber'] = {amount = 25, label = "Goma", reusable = false}}}
},

Brakes = {

    ['stock_brakes'] = {label = "Frenos Originales", usability = {exclusive = {}, vehicletypes = {}}, power = 1.0, durability = 30.0, repair = {['iron'] = {amount = 15, label = "Hierro", reusable = false}}},
    ['race_brakes'] = {label = "Frenos Racing", usability = {exclusive = {}, vehicletypes = {}}, power = 2.0, durability = 20.0, repair = {['iron'] = {amount = 15, label = "Hierro", reusable = false}}},
    ['car_brakes'] = {label = "Frenos de Carbono", usability = {exclusive = {}, vehicletypes = {}}, power = 2.2, durability = 20.0, repair = {['iron'] = {amount = 15, label = "Hierro", reusable = false}}},
    ['dis_brakes'] = {label = "Frenos de Doble disco", usability = {exclusive = {}, vehicletypes = {}}, power = 2.2, durability = 20.0, repair = {['iron'] = {amount = 15, label = "Hierro", reusable = false}}},
    ['bla_brakes'] = {label = "Frenos Black-K", usability = {exclusive = {}, vehicletypes = {}}, power = 2.1, durability = 20.0, repair = {['iron'] = {amount = 15, label = "Hierro", reusable = false}}},
    ['dor_brakes'] = {label = "Frenos Dorados", usability = {exclusive = {}, vehicletypes = {}}, power = 2.0, durability = 20.0, repair = {['iron'] = {amount = 15, label = "Hierro", reusable = false}}},
    ['az_brakes'] = {label = "Frenos Azules", usability = {exclusive = {}, vehicletypes = {}}, power = 2.2, durability = 20.0, repair = {['iron'] = {amount = 15, label = "Hierro", reusable = false}}},
    ['ver_brakes'] = {label = "Frenos Verdes", usability = {exclusive = {}, vehicletypes = {}}, power = 2.1, durability = 20.0, repair = {['iron'] = {amount = 15, label = "Hierro", reusable = false}}},
    ['brfr_brakes'] = {label = "Frenos Rosa", usability = {exclusive = {}, vehicletypes = {}}, power = 2.1, durability = 20.0, repair = {['iron'] = {amount = 15, label = "Hierro", reusable = false}}},
    ['freblu_brakes'] = {label = "Frenos Blue dimon", usability = {exclusive = {}, vehicletypes = {}}, power = 2.1, durability = 20.0, repair = {['iron'] = {amount = 15, label = "Hierro", reusable = false}}},
    ['fregren_brakes'] = {label = "Frenos Green Alcantara", usability = {exclusive = {}, vehicletypes = {}}, power = 2.1, durability = 20.0, repair = {['iron'] = {amount = 15, label = "Hierro", reusable = false}}},
    ['frelima_brakes'] = {label = "Frenos Lima", usability = {exclusive = {}, vehicletypes = {}}, power = 2.1, durability = 20.0, repair = {['iron'] = {amount = 15, label = "Hierro", reusable = false}}},
    ['freros_brakes'] = {label = "Frenos Rojo Chino", usability = {exclusive = {}, vehicletypes = {}}, power = 2.1, durability = 20.0, repair = {['iron'] = {amount = 15, label = "Hierro", reusable = false}}},
    ['frgr_brakes'] = {label = "Frenos Abs", usability = {exclusive = {}, vehicletypes = {}}, power = 2.1, durability = 20.0, repair = {['iron'] = {amount = 15, label = "Hierro", reusable = false}}},
    ['goldfre_brakes'] = {label = "Frenos Golden dimon", usability = {exclusive = {}, vehicletypes = {}}, power = 2.1, durability = 20.0, repair = {['iron'] = {amount = 15, label = "Hierro", reusable = false}}},
    ['blap_brakes'] = {label = "Frenos Black-P", usability = {exclusive = {}, vehicletypes = {}}, power = 2.0, durability = 20.0, repair = {['iron'] = {amount = 15, label = "Hierro", reusable = false}}}
},

SparkPlugs = {

    ['stock_sparkplugs'] = {label = "Bujias de Fabrica", usability = {exclusive = {}, vehicletypes = {}}, durability = 50.0, startbreak = 25.0, minfail = 10000, maxfail = 50000},
    ['pun_sparkplugs'] = {label = "Bujias Punta Nega", usability = {exclusive = {}, vehicletypes = {}}, durability = 50.0, startbreak = 25.0, minfail = 20000, maxfail = 60100},
    ['blu_sparkplugs'] = {label = "Bujias Beru Ulta-X", usability = {exclusive = {}, vehicletypes = {}}, durability = 50.0, startbreak = 25.0, minfail = 20000, maxfail = 60500},
    ['red_sparkplugs'] = {label = "Bujias Marussi", usability = {exclusive = {}, vehicletypes = {}}, durability = 50.0, startbreak = 25.0, minfail = 20000, maxfail = 60200},
    ['ngk_sparkplugs'] = {label = "Bujias NGK", usability = {exclusive = {}, vehicletypes = {}}, durability = 60.0, startbreak = 15.0, minfail = 20000, maxfail = 60000},
    ['bluep_sparkplugs'] = {label = "Bujias BLUE", usability = {exclusive = {}, vehicletypes = {}}, durability = 60.0, startbreak = 15.0, minfail = 20000, maxfail = 60000},
    ['critalp_sparkplugs'] = {label = "Bujias CRISTAL", usability = {exclusive = {}, vehicletypes = {}}, durability = 60.0, startbreak = 15.0, minfail = 20000, maxfail = 60000},
    ['goldep_sparkplugs'] = {label = "Bujias GOlDEM", usability = {exclusive = {}, vehicletypes = {}}, durability = 60.0, startbreak = 15.0, minfail = 20000, maxfail = 60000},
    ['kob_sparkplugs'] = {label = "Bujias KOBA", usability = {exclusive = {}, vehicletypes = {}}, durability = 60.0, startbreak = 15.0, minfail = 20000, maxfail = 60000},
    ['scerop_sparkplugs'] = {label = "Bujias ECO", usability = {exclusive = {}, vehicletypes = {}}, durability = 60.0, startbreak = 15.0, minfail = 20000, maxfail = 60000}
},
}

Config.Text = setmetatable({}, {
    __index = function(tbl, key)
        return _t(key)
    end
})


function SendTextMessage(msg)
    if Config.Framework == 'QBCore' then
        local QBCore = exports['qb-core']:GetCoreObject()
        QBCore.Functions.Notify(msg, 'primary', 4000)
    else
        TriggerEvent('esx:showNotification', msg)
    end
end

```
