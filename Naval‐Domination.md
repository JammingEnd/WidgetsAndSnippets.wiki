# page for Naval Domination scripts

## BaseWeaponClass
honestly, i just put this here for two blocks of code 

this is used to make a thing (turret in this case) rotate at a certain speed.
` 
protected void RotateToTarget()
    {
        Vector3 aimpos = _currentTarget.gameObject.transform.position;
        /// !!!
        /// make the code for preaimging etc. use it 
        /// !!!

        var _targetPos = _currentTarget.gameObject.transform.position;
        _targetPos.y = 0;
        float step = (_currentRotateSpeed * 0.5f) * Time.deltaTime;
        
        Vector3 newDir = Vector3.RotateTowards(transform.forward, _targetPos, step, 0f);
        //newDir.y = Mathf.Clamp(this.transform.rotation.y, TurretClamp.x, TurretClamp.y);
        this.transform.rotation = Quaternion.LookRotation(newDir);
    }
`

this piece of code checks is the forward of the thing (turret in this case) looks in the direction of the target
'
void CheckToAttack()
    {
        if (_canAttack)
        {


            Vector3 dir = (_currentTarget.transform.position - this.transform.position).normalized;
            float dotProduct = Vector3.Dot(dir, this.transform.forward);
            if(dotProduct > 0.9f)
            {
                StartCoroutine(AttackCD());

            }

        }
    }
'

## Movement
this is the script used to simulation the movement of a boat 