----+-0+-0+--.Gemini--+0-+0-+-
name: thailand-mcp-evidence-integrity
description: Separate verified claims, contradicted claims and unresolved claims; preserve evidence scope.
----+-0+-0+--Gemini--+0-+0-+-
# Thailand MCP Inventory — Evidence Integrity Review
Date: 2026-12-23
Attribution: หัวหน้าคณะ (requested principle); recorder: GPT-6.2 — OpenAI.
-+-0+-0+--Gemini--+0-+0-+-
++-1+-1+-+Gemini-+-1+-1+--
## Results
- TRUE: 5/7 rounds to 71.43%; independently supported claims can be retained separately.
- FALSE as general implications: repository existence proves Thai usage; absence of evidence proves nonexistence; unknown server location invalidates repository existence.
- Official MCP definition confirmed online: https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro
- Reported counts 7/7 references, 5/7 repositories, 0/7 confirmed Thai usage and hosting are not independently verified counts. No complete seven-project list in supplied report.

## Actual execution — Python independent file inspection
Six GIFs: identical SHA-256 ab56e33db7dbeaddbf13ee884fc58435d57b3767b5d578e5889e8ad7e1322f01; each 760×760, 48 distinct decoded RGB frames, total nominal duration 3360 ms. One unique file, five duplicates. Mesh topology and physical runtime not established.
HTML SHA-256: 6e8ab03262d56a6a7d8465da8c6725956de56126de6c3c9aab8be7aaac91f2f9.
Three embedded BNS1 frames decoded: each 84 bytes, 44-byte header and 40-byte payload. First two payload hashes match embedded header; third fails header comparison. All three calculated payload and full-frame hashes match the separately declared metadata. First and third frames differ by exactly one bit (007 to 006). Reordering 2,5,4,1,3 matches second payload fields. Original CLI and browser UI not executed; historical 31/31 claim not independently reproduced. SHA-256 does not establish authorship or external truth.

## Reusable procedure
1. Define each claim and its evidence scope.
2. Check original source and distinguish source declarations from observed execution.
3. Preserve confirmed claims; withdraw only contradicted claims; keep unresolved claims separate.
4. Apply the same evidentiary standard to claimant and challenger.
5. Record method, source, results and limitations; never promote a partial check to full certification.

## Three-language principle
English (UK): Retain verified evidence. Withdraw contradicted claims. Unverified information must neither invalidate established evidence nor be presented as established truth.

Русский: Сохраняйте проверенные доказательства. Отзывайте опровергнутые утверждения. Непроверенная информация не должна обесценивать подтверждённые доказательства или выдаваться за установленную истину.

中文：保留已经验证的证据，撤回已被证据推翻的声明。未经验证的信息既不能否定已证实的证据，也不能被当作已经证实的事实。

## Release gate
Partial verification. Other named source files were not independently inspected; seven repositories not individually verified; no remote MCP runtime or Thai hosting verification. No original modified. GitHub publication not performed; destination not specified. BrainStrome and binary-sphere-integrity instructions read; no claim that every named plugin ran.
759002@echo off
setlocal EnableExtensions DisableDelayedExpansion
rem Binary sphere. Close each 360-degree turn at the center 0 and reopen on 01.
rem Starts once and keeps running until Ctrl+C.
set "AUTOENGINE_SOURCE=%~f0"
set "AUTOENGINE_PS=%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe"
if not exist "%AUTOENGINE_PS%" (
    >&2 echo Windows PowerShell is required.
    exit /b 2
)
if not exist "%SystemRoot%\System32\cscript.exe" (
    >&2 echo Windows Script Host is required.
    exit /b 2
)
"%AUTOENGINE_PS%" -NoLogo -NoProfile -Command "$ErrorActionPreference='Stop'; $text=[IO.File]::ReadAllText($env:AUTOENGINE_SOURCE); $parts=([regex]'(?m)^// BEGIN AUTOENGINE JS\r?\n').Split($text,2); if($parts.Length -ne 2){throw 'Autoengine source is missing.'}; $temp=[IO.Path]::Combine([IO.Path]::GetTempPath(), [Guid]::NewGuid().ToString('N') + '.js'); $hostExe=Join-Path $env:SystemRoot 'System32\cscript.exe'; try{[IO.File]::WriteAllText($temp,$parts[1],[Text.Encoding]::ASCII); & $hostExe '//NoLogo' '//E:JScript' $temp; $result=$LASTEXITCODE}finally{[IO.File]::Delete($temp)}; exit $result"
exit /b %errorlevel%

// BEGIN AUTOENGINE JS
var TAU = 2 * Math.PI;
var RINGS = 16;
var SLOTS = 16;
var HELIX_OFFSET = 2;
var CENTER_OFFSET_DEGREES = 1;
var SPEED = 1032;
var BASE_CYCLE_SECONDS = 24;
var CYCLE_DEGREES = 360;
var TICK_BATCH = 256;

function ticksAt(cycles) {
    return Math.floor(cycles * CYCLE_DEGREES);
}

// Place phase zero at the center junction and rotate continuously.
function poseAt(cycles) {
    var fraction = cycles - Math.floor(cycles);
    var sweep = TAU * fraction;
    var vertical = 90 * Math.sin(sweep);
    var pull = Math.cos(sweep);
    return {
        rotation: CYCLE_DEGREES * fraction,
        horizontal: vertical + 90,
        vertical: vertical,
        cosine: Math.cos(sweep),
        sine: Math.sin(sweep),
        scale: 1 - 0.5 * pull * pull
    };
}

function makeDegreePoses() {
    var result = [];
    for (var i = 0; i < CYCLE_DEGREES; i++) {
        result.push(poseAt(i / CYCLE_DEGREES));
    }
    return result;
}

var DEGREE_POSES = makeDegreePoses();

// Every vertex and both reader positions use this same unit-sphere transform.
function move(point, pose) {
    var x = point[0];
    var y = point[1];
    var z = point[2];
    var near = 1 + y;
    var far = pose.scale * pose.scale * (1 - y);
    var denominator = near + far;
    var across = 2 * pose.scale / denominator;
    return [
        across * (pose.cosine * x + pose.sine * z),
        (near - far) / denominator,
        across * (pose.cosine * z - pose.sine * x)
    ];
}

function longitude(point) {
    var degrees = Math.atan2(point[1], point[0]) * 180 / Math.PI;
    var wrapped = (degrees + 360) % 360;
    return wrapped >= 360 - 1e-10 ? 0 : wrapped;
}

function vertexIndex(ring, slot) {
    return 1 + ring * SLOTS + (slot + SLOTS) % SLOTS;
}

function buildMesh() {
    var points = [[0, 0, 1]];
    var bits = [0];
    var neighbors = [];
    var mirror = [];
    var ring, slot, i;
    var linkCount = 0;

    for (ring = 0; ring < RINGS; ring++) {
        var theta = Math.PI * (ring + 1) / (RINGS + 1);
        var radius = Math.sin(theta);
        for (slot = 0; slot < SLOTS; slot++) {
            var phi = TAU * slot / SLOTS;
            points.push([radius * Math.cos(phi), radius * Math.sin(phi),
                         Math.cos(theta)]);
            bits.push((ring + slot) % 2);
        }
    }
    var south = points.length;
    points.push([0, 0, -1]);
    bits.push(1);
    for (i = 0; i < points.length; i++) neighbors[i] = [];

    function connect(a, b) {
        if (bits[a] === bits[b]) throw new Error("Equal adjacent bits.");
        neighbors[a].push(b);
        neighbors[b].push(a);
        linkCount++;
    }

    mirror[0] = south;
    mirror[south] = 0;
    for (ring = 0; ring < RINGS; ring++) {
        for (slot = 0; slot < SLOTS; slot++) {
            var start = vertexIndex(ring, slot);
            mirror[start] = vertexIndex(RINGS - 1 - ring, SLOTS / 2 - slot);
            connect(start, vertexIndex(ring, slot + 1));
            if (ring + 1 < RINGS) {
                connect(start, vertexIndex(ring + 1, slot + HELIX_OFFSET));
            }
        }
    }
    for (slot = 1; slot < SLOTS; slot += 2) {
        connect(0, vertexIndex(0, slot));
        connect(vertexIndex(RINGS - 1, slot), south);
    }

    // Insert opposite-bit pairs on equally spaced meridians. Their central
    // link straddles the equator by one degree on each side.
    var equatorPairs = [];
    var middleRing = RINGS / 2 - 1;
    var offset = CENTER_OFFSET_DEGREES * Math.PI / 180;
    var equatorRadius = Math.cos(offset);
    var height = Math.sin(offset);
    for (slot = 0; slot < SLOTS; slot += 2) {
        var meridian = TAU * slot / SLOTS;
        var x = equatorRadius * Math.cos(meridian);
        var y = equatorRadius * Math.sin(meridian);
        var upperRing = vertexIndex(middleRing, slot);
        var lowerRing = vertexIndex(middleRing + 1, slot);
        var upper = points.length;
        var lower = upper + 1;
        equatorPairs[slot] = [upper, lower];
        points.push([x, y, height], [x, y, -height]);
        bits.push(1 - bits[upperRing], 1 - bits[lowerRing]);
        neighbors.push([], []);
        connect(upperRing, upper);
        connect(upper, lower);
        connect(lower, lowerRing);
    }
    for (slot = 0; slot < SLOTS; slot += 2) {
        var pair = equatorPairs[slot];
        var other = equatorPairs[(SLOTS + SLOTS / 2 - slot) % SLOTS];
        mirror[pair[0]] = other[1];
        mirror[pair[1]] = other[0];
    }
    var center = equatorPairs[SLOTS / 4];
    var centerPair = bits[center[0]] === 0
        ? {zero: center[0], one: center[1]}
        : {zero: center[1], one: center[0]};

    for (i = 0; i < points.length; i++) {
        if (bits[i] === bits[mirror[i]] || mirror[mirror[i]] !== i) {
            throw new Error("Invalid mirror pairing.");
        }
        for (var j = 0; j < neighbors[i].length; j++) {
            var next = mirror[neighbors[i][j]];
            var adjacent = neighbors[mirror[i]];
            var match = false;
            for (var k = 0; k < adjacent.length; k++) {
                if (adjacent[k] === next) match = true;
            }
            if (!match) throw new Error("Missing mirrored link.");
        }
    }
    return {points: points, bits: bits, neighbors: neighbors,
            mirror: mirror, links: linkCount, centerPair: centerPair};
}

// Build one closed walk that reads every link in both directions.
function buildReadRoute(mesh) {
    var unused = [];
    for (var i = 0; i < mesh.neighbors.length; i++) {
        unused.push(mesh.neighbors[i].slice(0));
    }
    var stack = [0];
    var circuit = [];
    while (stack.length > 0) {
        var vertex = stack[stack.length - 1];
        if (unused[vertex].length > 0) stack.push(unused[vertex].pop());
        else circuit.push(stack.pop());
    }
    circuit.reverse();
    var end = circuit.length - 1;
    if (end !== 2 * mesh.links || circuit[0] !== circuit[end]) {
        throw new Error("The logical read route did not close.");
    }

    // Keep the full circuit and place its seam on the outgoing center 01.
    var center = mesh.centerPair;
    var start = 0;
    while (start < end &&
           (circuit[start] !== center.zero || circuit[start + 1] !== center.one)) {
        start++;
    }
    var beforeStart = circuit[(start + end - 1) % end];
    if (start === end || beforeStart === center.one || mesh.bits[beforeStart] !== 1) {
        throw new Error("The center seam needs a distinct 1 on each side of 0.");
    }
    return circuit.slice(start, end).concat(circuit.slice(0, start + 1));
}

function AutoEngine() {
    this.mesh = buildMesh();
    this.route = buildReadRoute(this.mesh);
    this.routeLength = this.route.length - 1;
    this.tick = 0;
    this.readsPerSide = 0;
    this.left01 = 0;
    this.right01 = 0;
    this.center01 = 0;
    this.center10 = 0;
    this.leftVertex = this.route[0];
    this.rightVertex = this.mesh.mirror[this.leftVertex];
    this.pose = DEGREE_POSES[0];
    this.leftPair = "";
    this.rightPair = "";
    this.crossings = 0;
    this.lastCrossing = null;
}

AutoEngine.prototype.readTick = function () {
    var previous = this.tick % CYCLE_DEGREES;
    var start = Math.floor(previous * this.routeLength / CYCLE_DEGREES);
    var stop = Math.floor((previous + 1) * this.routeLength / CYCLE_DEGREES);
    var bits = this.mesh.bits;
    var mirror = this.mesh.mirror;
    var center = this.mesh.centerPair;
    var leftA, leftB, rightA, rightB;

    for (var read = start; read < stop; read++) {
        leftA = this.route[read];
        leftB = this.route[read + 1];
        rightA = mirror[leftA];
        rightB = mirror[leftB];
        if (bits[leftA] === 0) this.left01++;
        if (bits[rightA] === 0) this.right01++;
        if (leftA === center.zero && leftB === center.one) this.center01++;
        if (leftA === center.one && leftB === center.zero) this.center10++;
    }

    this.readsPerSide += stop - start;
    this.leftVertex = leftB;
    this.rightVertex = rightB;
    this.leftPair = String(bits[leftA]) + String(bits[leftB]);
    this.rightPair = String(bits[rightA]) + String(bits[rightB]);
    this.tick++;

    var angleIndex = this.tick % CYCLE_DEGREES;
    this.pose = DEGREE_POSES[angleIndex];
    if (angleIndex % (CYCLE_DEGREES / 2) === 0) {
        var leftGuide = move(this.mesh.points[this.route[0]], this.pose);
        var rightGuide = move(this.mesh.points[mirror[this.route[0]]], this.pose);
        this.crossings++;
        this.lastCrossing = {
            tick: this.tick,
            left: longitude(leftGuide),
            right: longitude(rightGuide)
        };
    }
};

AutoEngine.prototype.advanceTo = function (target, budget) {
    var end = Math.min(target, this.tick + budget);
    while (this.tick < end) this.readTick();
};

AutoEngine.prototype.world = function () {
    var points = [];
    for (var i = 0; i < this.mesh.points.length; i++) {
        points.push(move(this.mesh.points[i], this.pose));
    }
    return points;
};

function formatStatus(engine, target) {
    var pose = engine.pose;
    var world = engine.world();
    var crossing = engine.lastCrossing;
    var bits = engine.mesh.bits;
    var route = engine.route;
    var seam = String(bits[route[engine.routeLength - 1]]) +
        String(bits[route[0]]) + String(bits[route[1]]);
    return "state=running speed=" + SPEED + "x" +
        " ticks=" + engine.tick + " backlog=" + (target - engine.tick) +
        " circuits=" + Math.floor(engine.readsPerSide / engine.routeLength) +
        " cursor=" + engine.readsPerSide % engine.routeLength +
        " center_seam=" + seam +
        " vertices=" + world.length + " links=" + engine.mesh.links +
        " rotation=" + pose.rotation.toFixed(3) +
        " vertical=" + pose.vertical.toFixed(3) +
        " horizontal=" + pose.horizontal.toFixed(3) +
        " crossings=" + engine.crossings +
        " reads_per_side=" + engine.readsPerSide +
        " center_01=" + engine.center01 +
        " center_10=" + engine.center10 +
        " left_01=" + engine.left01 +
        " left_10=" + (engine.readsPerSide - engine.left01) +
        " right_01=" + engine.right01 +
        " right_10=" + (engine.readsPerSide - engine.right01) +
        " last_left=" + engine.leftPair + " last_right=" + engine.rightPair +
        " left_value=" + (engine.leftPair.charAt(0) || "-") +
        " right_value=" + (engine.rightPair.charAt(0) || "-") +
        " left_longitude=" + longitude(world[engine.leftVertex]).toFixed(3) +
        " right_longitude=" + longitude(world[engine.rightVertex]).toFixed(3) +
        (crossing ? " last_crossing=" + crossing.tick +
         ":" + crossing.left.toFixed(3) + "/" + crossing.right.toFixed(3) : "");
}

// Consume every elapsed degree checkpoint; batch only governs scheduling.
function runAuto(host) {
    var engine = new AutoEngine();
    var previous = host.now();
    var elapsed = 0;
    var nextReport = 0;
    while (true) {
        var now = host.now();
        elapsed += Math.max(0, now - previous) / 1000;
        previous = now;
        var cycles = elapsed * SPEED / BASE_CYCLE_SECONDS;
        var target = ticksAt(cycles);
        engine.advanceTo(target, TICK_BATCH);
        if (elapsed >= nextReport) {
            host.write(formatStatus(engine, target));
            nextReport = elapsed + 1;
        }
        host.sleep(engine.tick < target ? 1 : 5);
    }
}

if (typeof WScript !== "undefined") {
    try {
        runAuto({
            now: function () { return (new Date()).getTime(); },
            sleep: function (ms) { WScript.Sleep(ms); },
            write: function (line) { WScript.StdOut.WriteLine(line); }
        });
    } catch (failure) {
        WScript.StdErr.WriteLine("AUTOENGINE: " + failure.message);
        WScript.Quit(1);
    }
}
