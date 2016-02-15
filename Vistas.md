#Vistas y searchs interesantes

      <!--SEARCH-->
      <!-- SEARCH HUESPEDES -->
       <record model="ir.ui.view" id="res_partner_view_inherit_search">
        <field name="name">Filtros de Huespedes</field>
        <field name="model">res.partner</field>
        <field name="inherit_id" ref="base.view_res_partner_filter" />
        <field name="arch" type="xml">
        <xpath expr="filter[@string='Persons']" position='before'>
        <filter name="huespedes" string="Huesped"
        domain="[('es_huesped','=',1)]"/>
        </xpath>
        </field>
        </record>

        <!--SEARCH DE CAMAS-->
        <record model="ir.ui.view" id="product_template_view_inherit_search">
        <field name="name">Filtros de Camas</field>
        <field name="model">product.template</field>
        <field name="inherit_id" ref="product.product_template_search_view" />
        <field name="arch" type="xml">
        <xpath expr="filter[@string='Can be Sold']" position='before'>
        <filter name="camas" string="Cama"
        domain="[('es_cama','=',1)]"/>
        </xpath>
        </field>
        </record>