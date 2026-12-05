---
name: gpu-pods
description: "Rent and manage GPU servers on Hostino GPU cloud: what is free and its hourly price, create a pod (cost confirmed first), status, usage and cost, start, stop, restart, remove. Triggers: which GPUs are free, create a GPU pod, run PyTorch on a 4090, how much have I spent on GPUs, stop my idle pod, delete my pod."
---

# GPU pods

GPU time is billed from the account credit, by the hour, in toman.

## Look first

- `gpu_catalog`: GPUs you can rent now, with VRAM, hourly price and how many are free.
- `gpu_list_pods`, `gpu_pod_status`, `gpu_list_volumes`: the user's pods and storage.
- `gpu_usage`: usage and cost over time.
- `get_credit_balance`: whether the credit covers the plan.

## Create

1. **Plan the pod:** `gpu_deploy_pod` with the GPU from `gpu_catalog`, the count, the image (`pytorch-2.8` by default), the container disk, and a pod volume plus region or one of the user's network volumes. It returns the hourly cost and a confirmation phrase; nothing is created yet.
2. **Show the cost:** tell the user what it costs per hour, and that billing starts when the pod is created.
3. **Confirm:** the user **types** the phrase, then call `gpu_confirm` with exactly what they typed.

## Manage

| Action | Tool | Notes |
|---|---|---|
| Start | `gpu_pod_start`, then `gpu_confirm` | Returns a phrase the user types; billing starts again |
| Stop | `gpu_pod_stop` | GPU billing ends; the disk is still billed at the stopped rate. Running work is interrupted and files outside the volume (`/workspace`) are lost. Confirm first |
| Restart | `gpu_pod_restart` | Confirm first |
| Remove | `gpu_pod_terminate`, then `gpu_confirm` | Deletes the pod with its container disk and pod volume for good (a network volume is kept). Ask whether data must be saved first, and let the user type the phrase |

When the user asks to save money, find idle pods with `gpu_list_pods` and `gpu_usage`, and offer to stop them.
