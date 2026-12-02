# Ansible

Ansible 通过 SSH 和声明式任务编排远程主机，通常不需要在受管节点安装常驻 Agent。

## 基本流程

```text
Inventory → Playbook → Task → Module → Target Host
```

## 最小示例

```ini
# inventory.ini
[web]
web01.example.com ansible_user=ops
```

```yaml
---
- name: Ensure Nginx is installed and running
  hosts: web
  become: true
  tasks:
    - name: Install Nginx
      ansible.builtin.package:
        name: nginx
        state: present

    - name: Enable and start Nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

```bash
ansible-playbook -i inventory.ini --check --diff site.yml
ansible-playbook -i inventory.ini --limit web01.example.com site.yml
```

## 使用原则

- 先用 `--check --diff` 预览，再在单机或小范围执行。
- Inline Secret 不应提交；使用 Vault、外部 Secret 管理器或受控变量。
- 模块优先使用幂等的 `ansible.builtin.*`，避免无条件的 `shell`/`command`。
- 变更任务应提供失败处理、验证步骤和回滚方式。
- Playbook 纳入版本控制，并通过 Lint、语法检查与测试环境验证。
