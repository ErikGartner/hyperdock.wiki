Hyperdock tries to minimize the loss of the optimization target.

## Loss File

The `loss.json` format for the loss file is:

```json
{
  "status": "ok",
  "loss": 0.0
}
```

Status can be either *fail* or *ok*. When status is *ok* Hyperdock expects the float *loss* to indicate how well the optmization went, where smaller is considered better. 
