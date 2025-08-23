# FluxCode

A Better Way to Control Your Printer

Overview

FluxCode is a programming language for 3D printing designed to fix the core problems with G-code. By introducing event-driven architecture, parallel execution, and direct syntax, FluxCode enables faster printing, higher quality, and more complex multi-material builds.

The Problem with G-Code

Traditional G-code is stupid for a few simple reasons:

    Sequential commands cause unnecessary delays

    Rigid code structure makes real-time changes impossible

    Hardware-specific dialects mean your code isn't portable

    No built-in intelligence to fix issues on the fly

    Poor support for complex multi-material workflows

Even newer stuff like T-code is just a better version of the same old, command-driven system.

FluxCode Philosophy

FluxCode rethinks how you control your 3D printer with three core principles:

1. Event-Driven

Actions are triggered by what's happening (time, position, temperature, sensor data), not by a set of rigid commands. This enables true parallel processing and real-time adaptation.

2. Declarative

Just tell it what you want. The system figures out the best way to do it.

3. Hardware Abstraction

Write your code once, and it should work on any machine. FluxCode handles the hardware differences through a single interface layer.

Key Features

🚀 Parallel Execution

Multiple systems run at once with intelligent synchronization:
Code snippet

parallel {
  motion: follow_path(toolpath_layer_1)
  thermal: maintain_temp(nozzle=210°C, bed=60°C)
  material: adjust_flow(rate=dynamic_based_on_geometry)
  cooling: fan_speed(auto_based_on_layer_time)
}

🧠 Adaptive Intelligence

Real-time adjustments based on sensor feedback:
Code snippet

if (layer_adhesion < threshold) {
  adjust_temp(nozzle: +5°C)
  reduce_speed(20%)
  increase_bed_temp(2°C)
}

🎯 Declarative Syntax

Express what you're trying to do in plain English:
Code snippet

region "infill" {
  geometry: load("model.stl").slice(layer=5).infill_areas
  material: PLA
  density: 20%
  pattern: gyroid
  optimize_for: speed
}

🔧 Hardware Abstraction

Code snippet

printer {
  type: "cartesian" // System figures out the commands automatically
  extruders: [
    { material: "PLA", diameter: 0.4mm },
    { material: "PETG", diameter: 0.4mm }
  ]
  sensors: ["bed_level", "filament_runout", "thermal"]
}

📊 Built-in Analytics

Code snippet

monitor {
  layer_time: track_and_optimize
  material_usage: log_per_extruder
  quality_metrics: ["layer_adhesion", "dimensional_accuracy"]
}

Architecture

FluxCode has four main parts:

    Parser/Compiler - Turns FluxCode into optimized execution plans

    Runtime Engine - Manages the parallel execution and events

    Hardware Abstraction Layer - Translates the code to printer-specific commands

    Analytics & Feedback System - Collects data and enables the adaptive stuff

Sample FluxCode Program

Code snippet

# Multi-material phone case with embedded electronics
print "smartphone_case_v2" {
  
  materials {
    shell: TPU(shore_hardness=85A, color=black)
    electronics: ConductiveFilament(resistance=10ohm/cm)
    buttons: PLA(color=white)
  }
  
  settings {
    layer_height: 0.2mm
    optimize_for: quality
    supports: auto_generate
  }
  
  sequence {
    
    # Base shell layers 1-20
    layers(1..20) {
      region "shell" {
        material: shell
        walls: 3
        infill: 15% gyroid
      }
    }
    
    # Embedded electronics layer 21
    layer(21) {
      region "circuit_traces" {
        material: electronics
        path: load("circuit_pattern.svg")
        extrusion: precise_mode
      }
      
      region "shell_continuation" {
        material: shell
        exclude: circuit_traces.bounds
      }
    }
    
    # Remaining shell layers 22-40
    layers(22..40) {
      region "shell" {
        material: shell
        walls: 3
        infill: 15% gyroid
      }
      
      # Button inserts at layer 35
      if (current_layer == 35) {
        region "button_inserts" {
          material: buttons
          geometry: button_cavities
          print_in_place: true
        }
      }
    }
  }
  
  # Real-time quality control
  monitor {
    if (layer_adhesion < 0.8) {
      adjust_temp(nozzle: +3°C)
      reduce_speed(15%)
    }
    
    if (stringing_detected) {
      increase_retraction(0.5mm)
      adjust_temp(nozzle: -2°C)
    }
  }
}

Roadmap

Phase 1: Core Language (Current)

    [x] Language spec

    [x] Basic parser

    [x] Hardware layer design

Phase 2: Building It Out

    [ ] Runtime engine

    [ ] Integration with popular firmware (Marlin, Klipper)

    [ ] Basic slicer plugin

Phase 3: Advanced Stuff

    [ ] Machine learning for adaptive printing

    [ ] Cloud-based optimization

    [ ] Advanced multi-material support

Phase 4: Making it Real

    [ ] Slicer integrations (PrusaSlicer, Cura, Bambu Studio)

    [ ] Community tools and libraries

    [ ] Hardware manufacturer partnerships

Contributing

FluxCode is in early research and development. We welcome:

    Language design feedback

    Use cases and requirements

    Ideas and prototypes

    Testing with different printers

Technical Specifications

Minimum Requirements

    Python 3.8+

    32MB RAM for runtime

    Serial/USB capability

    Compatible firmware (Marlin 2.0+, Klipper, or FluxCode-native)

Supported Hardware

    FDM/FFF printers

    Multi-extruder systems

    Sensor-equipped printers

    CNC mills (experimental)

License

MIT License

Research & Citations

FluxCode builds upon research in:

    Additive manufacturing

    Real-time control

    Event-driven programming

    Hardware abstraction

Contact

For research collaboration or technical inquiries:

    Issues: GitHub Issues

    Discussions: GitHub Discussions

    Email: research@fluxcode.org

"Printing is not about following commands—it's about achieving intent."
