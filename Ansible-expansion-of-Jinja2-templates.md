In a nutshell:

    mkdir -p project/{template,output}
    cd project
    cat >playbook.yml <<'END'
    # vim: ts=2 sts=2 sw=2 et ai :
    ---
    - hosts: localhost
      gather_facts: no
      tasks:
        - name: load variables
          include_vars: variables.yml
        - name: create a file
          template:
            src: '{{ item }}'
            dest: 'output/{{ item | basename | regex_replace("\.j2", "") }}'
          with_fileglob:
            - templates/*.j2
          delegate_to: localhost
	END
    cat >variables.yml <<'END'
    # vim: ts=2 sts=2 sw=2 et ai :
    ---
    this: that
    hello:
      - world
      - everybody else
    END
    cp /path/to/my/templates/*.j2 template/

Then edit your templates in directory `template`, making sure they have a name ending with `.j2` (which will be eventually stripped when saving the output, expanded file).

When you are ready to expand the templates with variables in `variables.yml`, call `ansible-playbook -i localhost, playbook.yml` (the comma in the command is *not* an error):

	bash-4.3# dir templates/
	total 8
	-rw-r--r--    1 root     root            16 May 17 16:22 prova.xxx.j2
	-rw-r--r--    1 1000     1000            18 May 17 15:28 whatever.txt.j2

	bash-4.3# cat templates/whatever.txt.j2
	Ciao {{ tutti }}.

	bash-4.3# cat env.yml
	tutti: Mondo
	ever: last

    bash# ansible-playbook -i localhost, playbook.yml

    PLAY [localhost] ********************************************************************************************

    TASK [load variables] ***************************************************************************************
    ok: [localhost]

    TASK [create a file] ****************************************************************************************
    changed: [localhost -> localhost] => (item=/deploy/templates/prova.xxx.j2)
    changed: [localhost -> localhost] => (item=/deploy/templates/whatever.txt.j2)

    PLAY RECAP **************************************************************************************************
    localhost                  : ok=2    changed=1    unreachable=0    failed=0

	bash-4.3# dir output/
	total 8
	-rw-r--r--    1 root     root            10 May 18 11:28 prova.xxx
	-rw-r--r--    1 root     root            12 May 18 11:28 whatever.txt

	bash-4.3# cat output/whatever.txt
	Ciao Mondo.