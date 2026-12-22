#!/usr/bin/env python3
# SPDX-FileCopyrightText: 2026 Tomoya Suzuki
# SPDX-License-Identifier: BSD-3-Clause

import math
from dataclasses import dataclass


@dataclass(frozen=True)
class World:
    width: float
    high: float
    radius: float
    rand_x: float
    rand_y: float
    rand_r: float


@dataclass(frozen=True)
class TargetState:
    x: float
    y: float
    r: float
    limit_time: float


@dataclass(frozen=True)
class ShotPoint:
    x: float
    y: float
    remaining_time: float


@dataclass(frozen=True)
class ShotResult:
    judge: str
    xy: float | None
    evaluate_x: str
    x: float | None
    evaluate_y: str
    y: float | None
    elapsed_time: float


def generate_target(world: World, limit_time):
    if limit_time <= 0:
        return None

    x = world.width
    y = world.high
    r = world.radius

    target_x = x*world.rand_x
    target_y = y*world.rand_y
    target_r = r + r*world.rand_r

    if target_x <= target_r:
        target_x = target_x + target_r + r*world.rand_x

    if target_y <= target_r:
        target_y = target_y + target_r + r*world.rand_y

    return TargetState(target_x, target_y, target_r, limit_time)


def evaluate_shot(world: World, target: TargetState, shot: ShotPoint):

    if shot.remaining_time <= 0:
        return ShotResult("timeout", None, "timeout", None, "timeout", None, target.limit_time)

    diff_x = (target.x - shot.x)
    diff_y = (target.y - shot.y)
    diff_xy = math.hypot(diff_x, diff_y)
    time = target.limit_time - shot.remaining_time

    if diff_xy <= target.r:
        shot_judge = "hit"

    else:
        shot_judge = "miss"

    if (target.x >= (world.width/2) and diff_x > 0) or (target.x < (world.width/2) and diff_x < 0):
        evaluate_x = "near"

    elif (target.x >= (world.width/2) and diff_x < 0) or (target.x < (world.width/2) and diff_x > 0):
        evaluate_x = "far"

    else:
        evaluate_x = "just"

    if (target.y >= (world.high/2) and diff_y > 0) or (target.y < (world.high/2) and diff_y < 0):
        evaluate_y = "near"

    elif (target.y >= (world.high/2) and diff_y < 0) or (target.y < (world.high/2) and diff_y > 0):
        evaluate_y = "far"

    else:
        evaluate_y = "just"

    return ShotResult(shot_judge, diff_xy, evaluate_x, diff_x, evaluate_y, diff_y, time)
