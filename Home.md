# Summary
This package provides a way of representing an instants in time as years with fractional components.

* Useful for mathematical analysis of time series that spans multiple years.
* 2019.0 represents the start of 2019 in UTC. 2019.5 represents the exact middle of 2019 in UTC.

# Examples

    $ julia
                   _
       _       _ _(_)_     |  Documentation: https://docs.julialang.org
      (_)     | (_) (_)    |
       _ _   _| |_  __ _   |  Type "?" for help, "]?" for Pkg help.
      | | | | | | |/ _` |  |
      | | |_| | | | (_| |  |  Version 1.2.0 (2019-08-20)
     _/ |\__'_|_|_|\__'_|  |  Official https://julialang.org/ release
    |__/                   |
    
    julia> using TimeZones
    
    julia> using Stardates
    
    julia> zdt = ZonedDateTime(2019, 10, 19, 13, 36, 00, tz"America/Los_Angeles")
    2019-10-19T13:36:00-07:00
    
    julia> sd = Stardate(zdt)
    Stardate(2019.7996118721462)
    
    julia> canonical(sd)
    "2019.799611872146215"
    
    julia> short(sd)
    "2019.800"
