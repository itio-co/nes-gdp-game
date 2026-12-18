# NES GDP — มินิเกม (game)

repo นี้เก็บ **GDP (Game Design Proposal)** กลุ่ม **มินิเกม (game)** ของเกม Never Ending Story (public)
GDP แยกเป็นสาม repo ตามประเภท เพื่อแยกกลุ่มคนรีวิวและสิทธิ์การเข้าถึงของแต่ละประเภท (event อาจมีเนื้อเรื่องที่เป็นความลับ)

| ประเภท | repo | การมองเห็น | prefix |
|---|---|---|---|
| game (มินิเกม) | [nes-gdp-game](https://github.com/itio-co/nes-gdp-game) | public | `GAME-` |
| event (อีเวนต์ ตอน คดี) | [nes-gdp-event](https://github.com/itio-co/nes-gdp-event) | private | `EVENT-` |
| feature (ฟีเจอร์ ระบบ โหมด) | [nes-gdp-feature](https://github.com/itio-co/nes-gdp-feature) | private | `FEATURE-` |

repo อื่นที่เกี่ยวข้อง: [nes-gdp-event](https://github.com/itio-co/nes-gdp-event) (private) และ [nes-gdp-feature](https://github.com/itio-co/nes-gdp-feature) (private) ลิงก์ที่ชี้ไป repo private จะเปิดไม่ได้สำหรับคนที่ไม่มีสิทธิ์

## GDP คืออะไร

GDP คือข้อเสนอหรือมติด้านการออกแบบเกม (คล้าย ADR แต่เป็นเรื่องดีไซน์) ใช้ตกลงว่าจะเพิ่มหรือเปลี่ยนอะไรในเกมก่อนลงมือเขียนโค้ด
GDP ต่างจาก `GDD.md` ของแต่ละโมดูล: GDD บอกว่าโมดูลทำอะไรอยู่ตอนนี้ ส่วน GDP เสนอการเปลี่ยนแปลงและบันทึกการตัดสินใจ

## เลข GDP = prefix + เลข PR

id ของ GDP คือ **prefix ของประเภท + เลข PR ใน repo นี้** ใช้เลขสี่หลัก เช่น GAME-0001, PR #2 คือ GAME-0002
เลข PR นับแยกต่อ repo จึงเริ่มที่ 1 ใหม่ในแต่ละ repo prefix ช่วยให้รู้ว่าเป็นประเภทไหน
GDP ที่ย้ายมาจากเลขเดิม (GDP-00NN) เก็บเลขเดิมไว้ในฟิลด์ `legacy_id`

## กติกา

- **หนึ่ง GDP ต่อหนึ่ง PR** PR เพิ่มโฟลเดอร์ของ GDP นั้นเพียงอันเดียว
- **แก้ไขคือ commit บน PR เดิม** ไม่เปิด PR ใหม่สำหรับ revision ของ GDP เดิม
- **เปิด PR ใหม่ด้วยบัญชี itio-kido** เพื่อให้ Sanguansak อนุมัติในฐานะ code owner ได้
- **ห้ามปิดแล้วเปิด PR ใหม่** เพราะเลข PR จะเปลี่ยน และเลข GDP จะไม่ตรงกัน
- **พูดคุยกันใน comment ของ PR** คอมเมนต์ทีละบรรทัดได้เลย
- **merge หรือ close ตามคำตัดสินของ Sanguansak** ยอมรับ (accept) = merge, ปฏิเสธ (reject) = close
- ห้ามเปิด issue ใน repo นี้ เพื่อไม่ให้เลข PR กับเลข GDP เลื่อนไม่ตรงกัน
- เปลี่ยน `status` เฉพาะเมื่อ Sanguansak สั่งชัดเจนเท่านั้น

## โครงสร้างโฟลเดอร์

```
gdp/
  GAME-NNNN-<slug>/
    GAME-NNNN-<slug>.md   # ตัว proposal (มีไฟล์เดียวต่อโฟลเดอร์)
    <ไฟล์ประกอบ>.md            # เช่น storyboard
```

ลิงก์ข้าม GDP ใน repo เดียวกันใช้ relative link ส่วนลิงก์ข้าม repo ใช้ URL เต็มของ GitHub

## Frontmatter

```yaml
---
id: GAME-0001
legacy_id: GDP-0002         # เลขเดิมก่อนแยก repo (ถ้ามี)
title: ชื่อข้อเสนอ
type: minigame
status: proposed            # proposed | accepted | rejected | implemented | superseded
superseded_by:              # id ของ GDP ที่แทนที่ ใส่เมื่อ status เป็น superseded
modules: [event-core]
gdd_modules: []
source_wish_ids: []
target_version: 1.0.0
author: ชื่อผู้เขียน
created: 2026-12-05T14:35:00+07:00
seed_rev: 1
uses: []                    # id ของ GDP ที่ GDP นี้ใช้
used_by: []                 # id ของ GDP ที่ใช้ GDP นี้
pr_url: https://github.com/itio-co/nes-gdp-game/pull/1
kido_story: https://gitlab.com/itio-io/kido-brain/-/tree/...
kido_impl:                  # story สำหรับลงมือทำ (มีเฉพาะ GDP ที่เริ่มทำแล้ว)
---
```

| ฟิลด์ | ความหมาย |
|---|---|
| `id` | prefix + เลข PR ใน repo นี้ |
| `legacy_id` | เลข GDP-00NN เดิม |
| `pr_url` | PR ของ GDP นี้ใน repo นี้ |
| `kido_story` | story ใน kido-brain ที่เก็บ catalog |
| `kido_impl` | story สำหรับ implement โดยเฉพาะ |
| `seed_rev` | เลข revision สำหรับ seed ลงฐานข้อมูลเกม |
| `type` | ประเภทย่อยของ GDP |
| `status` | สถานะ: proposed, accepted, rejected, implemented หรือ superseded |

